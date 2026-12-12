# Navigation Engine, Tracking, and Alerting

## 1. Overview

SimpleRoute runs real-time cycling navigation on Wear OS inside `NavigationService` (an ongoing foreground service), receiving 1 Hz location fixes from `FusedLocationProviderClient`. `NavigationEngine` handles state calculation, route projection, and alert evaluation. Haptic alerts and screen wake events fire when approaching route maneuvers.

---

## 2. Position Tracking and Track Projection

GPS fixes are matched against the preloaded route trackpoint sequence using a sliding window Euclidean projection algorithm.

### Sliding Window Projection
Trackpoint lookups avoid full route traversal during ordinary cycling to minimize CPU and battery usage:
- Search Window: Evaluates trackpoints from index `max(0, currentIndex - 10)` to `min(lastIndex, currentIndex + 40)`.
- Metric: Spherical distance between the GPS coordinate and each candidate trackpoint; the smallest distance wins and becomes the new `currentIndex`.
- Route Re-entry Fallback: If the minimum distance within the window exceeds 120.0 m and unvisited trackpoints remain ahead, the engine falls back to a full route scan across all indices, letting the rider rejoin the route after a detour or missed turn.

### Progress Metrics
From the matched trackpoint index, the engine calculates:
- Off-Route Distance: Distance in meters from the raw GPS coordinate to the closest matched trackpoint.
- Distance Traveled: The precomputed cumulative track distance stored at the matched trackpoint.
- Distance Remaining: Total route distance minus distance traveled, clamped to a minimum of 0.0 m.
- Distance to Next Cue: First turn cue whose trackpoint offset is greater than the current index; distance = `max(0.0, nextCue.distanceFromStartMeters - distanceTraveled)`.

---

## 3. Dynamic 10-Second Alert Rule

Turn alerts are predictive, based on cyclist speed rather than a static distance threshold.

### Speed Evaluation and Fallback
- At or above 1.0 m/s, the engine uses the GPS speed fix directly.
- Below 1.0 m/s (stopped at lights, tight intersections), it applies a fallback cycling speed of 4.5 m/s (~16 km/h).

### Trigger Distance Formula
The trigger distance targets a 10-second warning horizon, clamped within safety bounds:

```text
effectiveSpeed = if (speedMps < 1.0) 4.5 else speedMps
triggerDistance = clamp(effectiveSpeed * 10.0, min = 25.0, max = 90.0)
```

- Minimum Clamp (25 m): Prevents late alerts during slow hill climbs or low-speed maneuvers.
- Maximum Clamp (90 m): Prevents premature alerts during high-speed descents that could confuse at earlier junctions.

### One-Shot Alert Firing
To prevent duplicate vibrations while traveling inside the trigger zone:
- An alert fires only when `distanceToNextCue <= triggerDistance` and `lastAlertedOffset != nextCue.offset`.
- Once triggered, `lastAlertedOffset` records the cue offset; subsequent updates targeting the same cue are ignored.
- After the rider passes the junction, the current track index surpasses the cue offset, advancing `nextCue` to the next maneuver and re-arming alert detection.

---

## 4. Directional Haptic Patterns

The watch delivers directional tactile cues via `HapticManager`.

### VibratorManager and Vibration Attributes
- API 31+ Devices: Uses `VibratorManager.defaultVibrator`.
- Older API Levels: Falls back to the direct `Vibrator` system service.
- Amplitude Modulation: Active pulses use explicit maximum amplitude (255) so vibrations stay sharp and perceptible through cycling gloves and road vibration.
- Power and Background Delivery: `VibrationAttributes.USAGE_ALARM` on Android 13+ (API 33+) and `AudioAttributes.USAGE_ALARM` on API 30–32, preventing Android from suppressing navigation haptics in ambient mode, background, or screen-off states.

### Vibration Timing Arrays
Waveforms alternate between off and on durations in milliseconds:

- Turn Left (TL, TSLL, TSHL, KL): Single long weighted pulse
  Pattern: `[0, 500]`
- Turn Right (TR, TSLR, TSHR, KR): Two crisp rapid tap pulses
  Pattern: `[0, 150, 100, 150]`
- Roundabout (RNDB): Three rolling cadence pulses
  Pattern: `[0, 100, 80, 100, 80, 250]`
- U-Turn (TU): Rapid alarm flutter pulses
  Pattern: `[0, 80, 50, 80, 50, 80]`
- Straight or Continue (C): Single short confirmation pulse
  Pattern: `[0, 120]`

---

## 5. UI Visualization Modes

`NavigationScreen` renders against a pure black background (`#000000`) for OLED power efficiency. Users toggle between modes via single tap or horizontal swipe.

### TurnArrowView (Mode A: Vector Turn Arrow)
- Center Canvas: Angled vector arrow matching the turn angle from BRouter cues, or a circular roundabout graphic showing the designated exit path.
- Styling: Cyan (`#00E5FF`) in active mode; high-contrast white with reduced stroke thickness in ambient mode.
- Context Text: Maneuver instruction or street name below the arrow.

### BreadcrumbMapView (Mode B: Bearing-Up Polyline Map)
- Rotating Canvas: Rotates by `-currentBearingDeg` so the direction of travel always points up on the round display.
- Track History: Completed trail in subdued slate gray (`#455A64`) in active mode, hidden in ambient mode.
- Upcoming Trail: High-contrast cyan polyline with directional path chevrons at regular intervals.
- Waypoints: Turn cues along the active slice shown as yellow circular nodes (`#FFD54F`).
- Rider Indicator: Fixed chevron centered on screen with an illuminated aura in active mode, an outline in ambient mode.

### ElevationProfileView (Bottom-Docked 2D Horizon Profile)
- Screen Placement: Docked at the bottom, occupying ~32% of screen height where round displays give maximum horizontal width.
- Window Bounds: 2000 m window — 500 m behind and 1500 m ahead of the rider.
- Rider Pinning: Rider marker fixed at exactly 25% width (`500m / 2000m`), giving visual anticipation of upcoming climbs and descents.
- Dynamic Scaling: Minimum vertical elevation span of 20 m so flat roads don't render as jagged peaks.
- Power Optimization: Gradient fill beneath the profile line is disabled in ambient mode, keeping only the path stroke.
- Current Elevation: Centered text showing current altitude in meters.

---

## 6. Location Processing and Alert Dispatch

Processing pipeline for each 1 Hz location fix:

```mermaid
flowchart TD
    A["1 Hz GPS Fix (LocationResult)"] --> B["NavigationEngine.processLocation"]
    B --> C["Sliding Window Match (lastIndex - 10 to lastIndex + 40)"]
    C --> D{"Within 120m Window?"}
    D -- Yes --> E["Update currentIndex"]
    D -- No --> F["Full Route Re-entry Scan"]
    F --> E
    E --> G["Compute Distance Traveled and Remaining"]
    G --> H["Identify Next TurnCue (offset > currentIndex)"]
    H --> I{"Next Cue Exists?"}
    I -- No --> J["Update NavigationState without Alert"]
    I -- Yes --> K["Evaluate Effective Speed (fallback 4.5 m/s if speed < 1.0 m/s)"]
    K --> L["Calculate triggerDistance = clamp(effectiveSpeed * 10, 25, 90)"]
    L --> M{"distanceToNextCue <= triggerDistance?"}
    M -- No --> J
    M -- Yes --> N{"lastAlertedOffset == nextCue.offset?"}
    N -- Yes --> J
    N -- No --> O["Create AlertEvent and update lastAlertedOffset"]
    O --> P["HapticManager.vibrateForTurn"]
    O --> Q["Acquire 4-second SCREEN_BRIGHT WakeLock"]
    O --> R["Emit AlertEvent to NavigationStateHolder"]
    J --> S["Publish NavigationState to UI Flow"]
    R --> S
```
