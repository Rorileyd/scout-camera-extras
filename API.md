# Scout Camera API v1

Scout Camera 1.0.0 includes API v1 in `ScoutCamera.dll`. This page covers setup, the public types, effect limits and unit conversions. The only runtime requirement beyond a working PEAK BepInEx 5 installation is the normal Scout Camera mod.

## Setup

1. Install Scout Camera in your PEAK profile. Reference the installed `ScoutCamera.dll` from your BepInEx project alongside `BepInEx.dll` and PEAK’s Unity assemblies. Disable **Copy Local** for these references.
2. Add `using ScoutCamera;` and put `[BepInDependency("ScoutCamera", "0.12.0")]` above your plugin class. The dependency ensures Scout Camera initializes first.
3. Register in `Awake` with your plugin’s unique GUID. Dispose the returned handle in `OnDestroy`. The following members go inside your existing `BaseUnityPlugin` class. Replace the GUID and the weather condition with your own.

```csharp
private System.IDisposable cameraRegistration;
private bool splashPending;

private void Awake()
{
    cameraRegistration = CameraApi.Register(
        "your.unique.plugin.guid", SampleCamera, OnRecordingChanged);
}

private void OnRecordingChanged(bool recording)
{
    splashPending = false;
}

// Call this from your own main-thread splash handler.
private void OnSplash()
{
    if (CameraApi.IsRecording) splashPending = true;
}

private CameraEffect SampleCamera(CameraFrame frame)
{
    var effect = new CameraEffect();
    if (frame.Y < 12f) effect.HumidityDelta = 0.2f;

    if (splashPending)
    {
        splashPending = false;
        effect.Deposit = LensDeposit.Water;
        effect.Xmm = 1f;
        effect.Ymm = -0.5f;
        effect.RadiusMm = 0.12f;
    }
    return effect;
}

private void OnDestroy() => cameraRegistration?.Dispose();
```

4. Build your plugin and place its DLL in the profile’s `BepInEx/plugins` folder. Ship only your own files. If you publish on Thunderstore, declare the dependency using the published Scout Camera package owner, name and version. The BepInEx GUID alone is insufficient for a Thunderstore dependency.

## CameraApi

```csharp
public static int Version { get; } 
public static int Revision { get; }
public static bool IsRecording { get; }
public static IDisposable Register(
    string id,
    Func<CameraFrame, CameraEffect> sample,
    Action<bool> recordingChanged = null);
public static bool TryGetFrame(out CameraFrame frame);
```

- `Version` is the API major version, currently 1. `Revision` is 1 in 0.12.0. The original 0.11.0 DLL predates the revision property. Require version 0.12.0 when using the new methods. `IsRecording` means a recording session is open. A session can span biome transitions and temporary suspensions. The stop notification occurs before the MP4 finishes encoding.
- `Register` accepts a unique, nonblank ID. Supply at least one callback. For session notifications alone, use `CameraApi.Register(id, null, OnRecordingChanged)`. Registering during a session immediately calls the lifecycle callback with `true`. Clear pending effects on stop.
- Register, query and dispose on the Unity main thread after Scout Camera initializes. Duplicate IDs and empty IDs raise `ArgumentException`. Omitting both callbacks raises `ArgumentNullException`. Registration and frame queries on the wrong thread raise `InvalidOperationException`.
- Callbacks run synchronously. Cache expensive lookups. A callback exception disables that registration and logs a warning. New registrations join the next sample. Disposing your registration during sampling discards your response. Repeated disposal is safe.
- `TryGetFrame` returns false until a sample exists. Scout Camera clears the snapshot at the beginning of each update and at session end. Use the sample callback for precise timing.
- Sampling follows Unity updates independently of encoded video frames. Blackouts can still have samples. Paused menus, loading screens, ghost or dead perspectives, cinematics, reports and zero game time skip sampling. Pending one-shot effects can therefore wait until the next eligible update.
- All integrations see the same pre-effect snapshot. Effects are local to the camera and follow its normal save and restore rules. The API does not send multiplayer messages, change scout health, expose the raw microphone or video files, or control recording.

## CameraFrame

This read-only struct contains values you can safely retain as a snapshot. Read a new sample to see how the simulation responded.

| Fields | Type | Meaning |
|---|---|---|
| `DeltaSeconds` | float | Scaled elapsed game time in seconds |
| `X`, `Y`, `Z` | float | Camera mount world position in Unity units |
| `Width`, `Height`, `Fps` | int | Output dimensions in pixels and target frames per second |
| `AirC`, `GlassC`, `CoreC` | float | Ambient, glass and internal temperatures in °C |
| `Humidity` | float | Relative humidity from 0 to 1 |
| `WindMps` | float | Relative air speed in m/s |
| `Rain`, `Snow` | float | Exposure rates before player multipliers |
| `InFog`, `Protected` | bool | PEAK rising fog exposure and camera damage protection |
| `Frost`, `Wetness`, `Dust`, `Mud`, `Haze`, `Crack`, `MicIce` | float | Current normalized amounts from 0 to 1 |

## CameraEffect

Return `default` for no change. Supply continuous fields each eligible update without multiplying them by elapsed time. Submit `Impact`, `HeatPulse` and `Deposit` once per incident. Each provider’s values are limited before combining them, then the combined values are limited again.

| Field | Type | Meaning and limits |
|---|---|---|
| `AirDeltaC` | float | Add up to ±100 °C. The resulting air temperature is bounded to −90 through 145 °C before custom fog. |
| `HumidityDelta` | float | Add −1 to 1. Final humidity stays between 0 and 1. |
| `Rain`, `Snow`, `Dust` | float | Sum additional intensity from 0 to 2 each before player multipliers. |
| `WindMps` | float | Add incoming air along the lens axis, up to 60 m/s. |
| `FreezingFog` | bool | Any true value saturates humidity, blocks sunlight, caps air at −20 °C and supplies frost moisture. |
| `Impact` | float | Strongest direct impact wins, capped at 36. Shock begins above 7 and randomized damage above 12. |
| `HeatPulse` | float | Add a burst of thermal energy in simulation units, up to 40. |
| `Deposit` | LensDeposit | One deposit per provider per update, applied in registration order while capacity remains. |
| `Xmm`, `Ymm` | float | Deposit centre in millimetres from the glass centre. Positive X points right and positive Y points down. |
| `RadiusMm` | float | Water bead radius up to 0.5 mm. Zero, negative or nonfinite values select the 0.1 mm default. Other materials use their own profiles. |

### LensDeposit

The enum values are `None = 0`, `Water = 1`, `Mud = 2`, `Dust = 3`, `Sand = 4`, `Ash = 5`, `Snow = 6` and `Ice = 7`. Unknown values and centres outside the circular glass are ignored. Explicit deposits bypass the weather sliders. The camera suppresses impacts and heat pulses while protected. Nonfinite positions are rejected and other nonfinite numeric inputs are treated as zero.

## Recording audio

These methods are on `CameraApi` from Scout Camera 0.12.0 onward. Use a different ID for each registration, retain its handle and dispose it on unload. All registrations share the same ID namespace. Prepare reusable sounds once on the main thread.

```csharp
public static IDisposable RegisterSound(string id, Func<CameraSound, SoundRule> rule);
public static bool PlaySound(CameraAudio audio, float gainDb = 0, float pitch = 1);
```

A rule operates on an active clip in the recording mix. PEAK continues playing the original sound to the player. For example, a mod can remove a feedback chime and substitute a recording of a mechanical click for a tool. This method belongs inside your plugin. Supply the actual clip names and a loaded, readable Unity clip.

```csharp
private System.IDisposable soundRules;

private void RegisterToolSounds(UnityEngine.AudioClip click)
{
    var recordedClick = CameraAudio.FromClip(click);
    soundRules = CameraApi.RegisterSound("your.unique.plugin.guid.audio", sound =>
    {
        if (sound.Clip == "MyTool_Reward")
            return new SoundRule { Mode = SoundMode.Exclude };

        if (sound.Clip == "MyTool_Activate")
            return new SoundRule {
                Mode = SoundMode.Include,
                Replacement = recordedClick,
                GainDb = -3f,
                ReplacementPitch = 0.95f
            };
        return default;
    });
}
```

### CameraSound and SoundRule

`CameraSound` is read-only. `Clip` and `Bus` are the current clip and output mixer group names. `SourceId` is the Unity instance ID. Pooled sources may change clips. `Included` describes the built-in decision before any rules. `Loop`, `Volume`, `Pitch` and `DistanceGain` describe the source and its attenuation. Rules run on the main thread while the mix is sampled, potentially many times per clip. Avoid I/O and repeated PCM conversion here.

| SoundRule field | Behavior |
|---|---|
| `Mode` | `SoundMode.Default` leaves the decision alone. `Include` treats the clip as audible to the camera. `Exclude` removes it. The last explicit decision wins. |
| `GainDb` | Gains add in dB. Each value and the total are bounded to −80 through +24. Zero is unchanged. |
| `Replacement` | A cached `CameraAudio`. Last non-null replacement wins. Replacing a filtered clip also requires `Include`. |
| `ReplacementPitch` | Playback ratio for the winning replacement, multiplied by the source pitch. Default 1, positive range 0.25–4. |
| `BypassCookingFilter` | Set to true to skip the built-in sizzle replacement for `Au_Cook` and keep the original game sound. An explicit replacement always takes priority. |

Rules apply to active, tracked, clip-backed world audio. They can override normal feedback classification. They cannot recover an untracked source, a clip that ended between samples, or a muted, virtual or disabled source. UI sources under a Canvas are normally skipped during discovery. Voice channels and the isolated end report have separate paths. The source volume, distance, SFX slider and simulated microphone still affect recorded sounds. Replacements follow the original playback clock and stop when the source stops. Use a matching duration for loops. Changing the replacement pitch does not alter PEAK playback.

### Custom sounds

- `CameraAudio.FromClip(UnityEngine.AudioClip clip)` copies and downmixes readable PCM. Load it decompressed before calling. Alternatively, `new CameraAudio(float[] mono, int sampleRate)` copies nonempty mono data at 8000–192000 Hz. Samples are limited to ±1.
- Call `CameraApi.PlaySound(cachedAudio, -3f, 1f)` once for a recording-only one-shot. It is mixed at the camera without positional attenuation, before microphone processing. It follows the SFX slider and bypasses source rules. No game AudioSource is created.
- The return value indicates queue acceptance. An open session and a valid camera sample are required. Null audio, pitch outside 0.25–4 or 32 pending sounds return false. Segment cuts clear playback. For reliable timing, consume a pending incident in your sample callback.
- Keep one-shot triggers outside per-source rules. Those callbacks run repeatedly and would start overlapping copies.

## HUD, modded statuses and post-processing

Use `CameraApi.RegisterVisual(string id, Func<CameraFrame, CameraVisual> visual)`. It returns an `IDisposable` and follows the same sampling window as physical effects. Return `default` when your effect is inactive. Visuals apply to recorded gameplay. They leave PEAK’s live UI, scout data and end report alone.

### Replacing a status or registering a new one

A mod that repurposes Web can replace its recorded symbol and color while keeping its native duration and position. A status without a PEAK slot can use its own strip. The following members assume your mod maintains the two state fields. Retain both handles and dispose them alongside your other registrations.

```csharp
private System.IDisposable webRule, customRule;
private bool customWebActive;
private float chargeFraction;

private void RegisterIndicators(UnityEngine.Sprite symbol)
{
    webRule = CameraApi.RegisterVisual("your.unique.plugin.guid.web", frame =>
        customWebActive ? new CameraVisual {
            Style = StatusStyle.Replace,
            Status = "Web",
            Color = UnityEngine.Color.cyan,
            Icon = symbol
        } : default);

    customRule = CameraApi.RegisterVisual("your.unique.plugin.guid.charge", frame =>
        new CameraVisual {
            Style = StatusStyle.Strip,
            Fraction = chargeFraction,
            Color = UnityEngine.Color.yellow,
            Icon = symbol
        });
}
```

| StatusStyle | Behavior |
|---|---|
| `None` | Leave statuses unchanged. Other visual fields still work. |
| `Replace` | Match `Status` by exact name. Optional `Color`, `Icon` and `Fraction` override native values. An omitted fraction uses PEAK’s amount. Width is limited to the available status space. |
| `Hide` | Skip the matched symbol and fill. Its normal space remains reserved. |
| `Strip` | Draw an independent segment above the main battery. Multiple strips share a row and wrap. This does not change stamina. |
| `Outline` | Draw a colored outline around the main battery while the fraction is positive. |

Native names are `Injury`, `Hunger`, `Cold`, `Poison`, `Crab`, `Curse`, `Drowsy`, `Weight`, `Hot`, `Thorns`, `Spores`, `Web`, `Arrow`, `Petrify` and `FlyTrap`. The last active matching replacement or hide rule wins. Petrification stays in its extra-battery space. A replacement requires an existing PEAK bar entry. Use a strip for effects without one. Status fills are opaque. A strip or outline defaults to full size and white. Set `Fraction` to a value from 0 to 1. Use one registration per simultaneous indicator.

### CameraVisual rendering fields

| Field | Behavior |
|---|---|
| `Hide` | Combine `CameraHud.Timestamp`, `Battery` and `Inventory` using bitwise OR. `None` keeps everything. `All` hides these three groups. Hiding the battery also hides strips and outlines. |
| `Overlay`, `OverlayRect`, `OverlayTint` | Draw a Unity Texture over the recorded HUD. The Rect uses normalized top-left coordinates with positive Y down. An unset rectangle covers the frame. Tint defaults to white. |
| `BeforeLens` | Apply a Unity Material to the captured scene before camera optics and contamination. |
| `BeforeHud` | Apply a Material after lens, grain and native interference but before HUD drawing. |
| `AfterHud` | Apply a Material to the complete recording including HUD and overlays. |
| `SuppressInterference` | Any true value skips the Scoutmaster signal pass. |

Materials use pass 0 with the previous image supplied as `_MainTex`. Each pass uses a temporary render target and writes back to the recording. Effects at the same stage run in registration order. Cache materials and textures, keep them alive through rendering, and release owned resources after disposing the registration. Each active pass costs two full-image blits. Use null for inactive passes. The API accepts Unity resources directly and does not expose the player camera or require changes to the shared URP renderer.


## Measurements

Use the public static `ScoutCamera.Measurements` class. All numeric constants, arguments and return values below use `float`. The biome helpers accept a case-sensitive `string`. The functions have no Unity dependency.

Use seconds, metres, millimetres on the glass and degrees Celsius. Scout Camera assumes one Unity world unit per metre. The lens simulation advances in 1/60 second steps. Integrate your own rates only once using `frame.DeltaSeconds`.

### Climate and thermal response

`AmbientC(biome)` and `RelativeHumidity(biome)` return the following simulation presets. PEAK supplies biome identity and fog exposure. The temperature scale is a camera model assumption.

| Biome | Air temperature | Relative humidity |
|---|---:|---:|
| Alpine | −8 °C | 0.56 |
| Mesa | 29 °C | 0.24 |
| Volcano | 38 °C | 0.24 |
| Roots or Tropics | 16 °C | 0.83 |
| Other or unknown | 16 °C | 0.56 |

Full native snowfall caps ambient temperature at `SnowC` (−11 °C). Rising fog uses `FogC` (−20 °C) and 100% humidity. Glass and core temperatures evolve independently. Adding `CameraEffect.Snow` increases lens exposure after the native ambient calculation. Supply `AirDeltaC` separately if your custom snow should also cool the air.

| Helper | Zero | Half | Full |
|---|---:|---:|---:|
| `FrostRateFraction(glassC)` | −1 °C | −4 °C | −7 °C |
| `ThawRateFraction(glassC)` | 1 °C | 8 °C | 15 °C |
| `ColdFaultFraction(coreC)` | 6 °C | −3 °C | −12 °C |
| `WindFraction(speedMps)` | 0 m/s | 9 m/s | 18 m/s |

These curves are linear between their endpoints and clamp to 0–1. A frost response of 0.5 scales the growth rate. Water, snow or freezing fog must also supply moisture. Wind fraction affects thermal exchange and drying. Microphone wind has a separate directional response.

### Glass geometry and size conversions

| Member | Meaning |
|---|---|
| `GlassRadiusMm` | 5.45 mm on a circular cover 10.9 mm across |
| `CropHeightMm`, `CropWidthMm` | Centred 16:9 crop, 5.25 mm high and approximately 9.33 mm wide |
| `WindowHeightMm(aspect)` | Visible height for a positive width-to-height ratio. Multiply by aspect to obtain visible width. |
| `DrawUnitsPerMm` | 1080 / 5.25 drawing units per mm on the reference grid |
| `DiscCoordinate(offsetMm)` | Signed offset to normalized coordinate on one axis. The centre is 0.5. |
| `DiscOffsetMm(coordinate)` | Inverse conversion. Both coordinate helpers allow off-glass positions. |
| `DropRadiusMm(savedSize)` | Multiply saved droplet size by 9 to get radius in mm. |
| `SavedDropSize(radiusMm)` | Divide radius in mm by 9 to get saved droplet size. |

Use millimetres directly in `CameraEffect`. The saved droplet scale is independent of glass radius. A saved size of 0.02 represents a 0.18 mm radius, or about 74 pixels in diameter at 1920 × 1080 before blur. A point can be on the disc but outside the visible crop.

```csharp
float radius = Measurements.GlassRadiusMm;
bool onGlass = xMm * xMm + yMm * yMm <= radius * radius;
float aspect = (float)frame.Width / frame.Height;
float pixelsPerMm = frame.Height / Measurements.WindowHeightMm(aspect);
```

### Motion, impacts and audio

- `GravityMps2` is 9.81 m/s² per g. `FullWindMps` is 18 m/s. `PrecipitationReferenceMps` is 8 m/s of incoming motion for precipitation flux.
- `ImpactIncrement(transmitted)` returns the transmitted damage increment before other rules. A score of 12 adds zero and 22 adds 0.09. This helper estimates transmitted impacts. `CameraEffect.Impact` uses the direct impact path. Neither score has a calibrated conversion to newtons or joules.
- `MixerGain(db)` maps dB to linear amplitude using 10 raised to the power of dB / 20. Inputs at or below −80 dB return zero. Approximately −6.02 dB gives half amplitude.
- `PeakVoiceMixDb` is the +17.1 dB VoiceMix gain read from PEAK’s Main mixer snapshot. The separate Effects return has its own gain. Scout Camera already applies the voice gain internally.

