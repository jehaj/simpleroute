# Foreground Service, Power Management, and Wear OS Lifecycle

This document covers the foreground service architecture, Android power management, and Wear OS lifecycle in SimpleRoute.

## 1. Purpose and Role of NavigationService

`NavigationService` manages active turn-by-turn cycling navigation on the watch as an ongoing foreground service:

- Continuous 1 Hz GPS tracking: High-accuracy position fixes via Google Play Services `FusedLocationProviderClient` (1000 ms interval, zero distance threshold).
- Route matching and Euclidean projection: Projects raw GPS fixes onto the loaded GPX trackpoint array via `NavigationEngine`, calculating remaining distance, elevation progress, off-track deviation, and progress toward upcoming cue points.
- Tactile and visual turn alerts: Dispatches multi-pulse directional vibration patterns through `HapticManager` and triggers wake events within the dynamic warning distance of an upcoming maneuver.
- Standalone execution: Runs independently of any smartphone or Bluetooth link once the route GPX is stored on the watch.

## 2. Android Requirements and Official Documentation

Android enforces strict policies on background operations, location tracking, and power consumption. SimpleRoute adheres to the following platform requirements:

- Foreground Services Overview: Continuous background execution perceptible to the user must run as a foreground service with an ongoing notification.
  Official guide: [Foreground services overview](https://developer.android.com/develop/background-work/services/foreground-services)
- Foreground Service Types (Location): On Android 10+ (API 29+) and Android 14+ (API 34+), services accessing location in the background must declare the `location` foreground service type in the manifest and pass it to `startForeground`.
  Official guide: [Foreground service types (location)](https://developer.android.com/develop/background-work/services/fg-service-types#location)
- Location Permissions: Continuous GPS tracking requires runtime grants of `ACCESS_FINE_LOCATION` and `ACCESS_COARSE_LOCATION`, plus notification permission on Android 13+ (API 33+).
  Official guide: [Request location permissions](https://developer.android.com/training/location/permissions)
- Wear OS Ambient Mode: Ambient mode engages when the wrist drops or the screen times out. Apps displaying active information must observe ambient lifecycle transitions and reduce redraw frequency to 0.1 Hz or lower.
  Official guide: [Wear OS Ambient Mode](https://developer.android.com/training/wearables/views/always-on)
- Keep Device Awake with WakeLock: Preventing deep CPU sleep during active tracking requires an explicit partial wake lock.
  Official guide: [Keep the device awake with WakeLock](https://developer.android.com/training/scheduling/wakelock)

## 3. Code Configuration References

Where each platform requirement is implemented in the codebase:

| Requirement | Target File | Description |
| :--- | :--- | :--- |
| Permissions and Types | `wear/src/main/AndroidManifest.xml` | Declares `WAKE_LOCK`, `ACCESS_FINE_LOCATION`, `ACCESS_COARSE_LOCATION`, `FOREGROUND_SERVICE`, `FOREGROUND_SERVICE_LOCATION`, and `POST_NOTIFICATIONS`. |
| Standalone Watch App | `wear/src/main/AndroidManifest.xml` | Declares `com.google.android.wearable.standalone` meta-data as `true`. |
| Activity Screen Wake | `wear/src/main/AndroidManifest.xml` | Declares `showWhenLocked="true"` and `turnScreenOn="true"` for `MainActivity`. |
| Service Declaration | `wear/src/main/AndroidManifest.xml` | Defines `NavigationService` with `exported="false"` and `foregroundServiceType="location"`. |
| Service Launch | `wear/src/main/java/dk/jehaj/simpleroute/navigation/NavigationStateHolder.kt` | Launches service via `ContextCompat.startForegroundService`. |
| Notification Channel | `wear/src/main/java/dk/jehaj/simpleroute/service/NavigationService.kt` | Creates `navigation_channel` with `IMPORTANCE_LOW` and disabled notification vibration. |
| Ongoing Notification | `wear/src/main/java/dk/jehaj/simpleroute/service/NavigationService.kt` | Builds persistent notification with `CATEGORY_NAVIGATION`, `PRIORITY_LOW`, single-top activity intent, and Stop Ride action. |
| Foreground Promotion | `wear/src/main/java/dk/jehaj/simpleroute/service/NavigationService.kt` | Calls `startForeground` with `FOREGROUND_SERVICE_TYPE_LOCATION`. |
| Notification Updates | `wear/src/main/java/dk/jehaj/simpleroute/service/NavigationService.kt` | Updates notification text with distance and upcoming cue information on each location update. |
| 1 Hz GPS Updates | `wear/src/main/java/dk/jehaj/simpleroute/service/NavigationService.kt` | Requests updates using `Priority.PRIORITY_HIGH_ACCURACY` with 1000 ms interval and 0 m distance threshold. |
| Partial Wake Lock | `wear/src/main/java/dk/jehaj/simpleroute/service/NavigationService.kt` | Acquires non-reference-counted `PARTIAL_WAKE_LOCK` named `SimpleRoute:NavWakeLock` with a 6-hour safety timeout. |
| Partial Wake Lock Release | `wear/src/main/java/dk/jehaj/simpleroute/service/NavigationService.kt` | Releases wake lock safely during navigation stop and service destruction. |
| Screen Wake on Alert | `wear/src/main/java/dk/jehaj/simpleroute/service/NavigationService.kt` | Acquires temporary `SCREEN_BRIGHT_WAKE_LOCK` with `ACQUIRE_CAUSES_WAKEUP` for 4000 ms upon reaching turn cue threshold. |
| Activity Wake on Alert | `wear/src/main/java/dk/jehaj/simpleroute/presentation/MainActivity.kt` | Listens to alert events from `NavigationStateHolder` and brings the display out of ambient state for 4000 ms. |
| Ambient Lifecycle Observer | `wear/src/main/java/dk/jehaj/simpleroute/presentation/MainActivity.kt` | Observes ambient transitions via `AmbientLifecycleObserver` and throttles update ticks to 0.1 Hz via `onUpdateAmbient`. |

## 4. Wear OS Specific Considerations

### 4.1 Samsung Galaxy Watch Power Management

Wear OS smartwatches (e.g. Samsung Galaxy Watch4/5/6) apply strict power saving policies:

- CPU Sleep Prevention: The application processor suspends background computation within seconds of the display turning off unless a `PARTIAL_WAKE_LOCK` is held. `NavigationService` holds a non-reference-counted partial wake lock for the duration of the ride to ensure uninterrupted 1 Hz location processing.
- Six-Hour Safety Timeout: The wake lock acquisition specifies a maximum duration of 21,600,000 ms (6 hours) so a forgotten ride cannot exhaust the battery.
- AMOLED Display Optimization: On OLED panels black pixels consume zero power. SimpleRoute enforces a pure black background (`#000000`) across all navigation screens.
- Ambient Mode Throttling: In ambient mode, `MainActivity` throttles visual updates via `AmbientLifecycleObserver`. Sensor processing continues at 1 Hz in the background service while Compose recompositions drop to 0.1 Hz, avoiding display processor wakeups until a turn alert occurs.
- Screen Wake on Alert: The display stays dimmed on straight sections. When `NavigationEngine` signals an alert, the app wakes the display for 4000 ms using `ACQUIRE_CAUSES_WAKEUP` so the rider can glance at the wrist without manual interaction.

### 4.2 Coexistence with Fitness Tracking Apps

Cyclists often run fitness recorders (Samsung Health, Strava, Garmin) alongside navigation:

- Shared Location Provider: `FusedLocationProviderClient` multiplexes GPS fixes across all client processes. SimpleRoute's 1 Hz updates do not block or conflict with concurrent workout tracking.
- Non-Intrusive Notifications: The ongoing notification uses `IMPORTANCE_LOW` and `PRIORITY_LOW` with vibrations disabled, so it does not override workout split announcements or calls from other apps.
- Haptic Independence: Haptic patterns use `VibratorManager` directly with distinct wave patterns for left, right, roundabout, and U-turn maneuvers; these short bursts do not disrupt ongoing sensor recording.

### 4.3 Standalone Execution Architecture

SimpleRoute is a standalone watch app:

- Manifest Independence: `com.google.android.wearable.standalone` is set to `true`.
- Local Processing Pipeline: GPX routes may arrive via Wearable `ChannelClient` or the local Wi-Fi web server, but navigation execution is 100% local — GPS sensing, projection math, cue detection, haptic generation, and rendering all run on watch hardware without network access or phone tethering.

## 5. Lifecycle and State Diagram

Interaction between `NavigationService`, the foreground lifecycle, ambient mode transitions, and screen wake triggers:

```mermaid
stateDiagram-v2
    [*] --> Idle

    Idle --> ServiceStarting : Start Navigation Intent Received
    ServiceStarting --> TrackingForeground : Channel Created and startForeground Invoked

    state TrackingForeground {
        [*] --> HighAccuracyGpsActive
        HighAccuracyGpsActive --> HighAccuracyGpsActive : 1 Hz FusedLocation Update

        state UI_DisplayState {
            [*] --> ScreenInteractive
            ScreenInteractive --> AmbientLowPower : Wrist Lowered or Inactivity Timeout
            AmbientLowPower --> ScreenInteractive : Screen Tap or Wrist Raise
            AmbientLowPower --> AlertScreenWoken : Cue Alert Triggered (ACQUIRE_CAUSES_WAKEUP)
            ScreenInteractive --> AlertScreenWoken : Cue Alert Triggered (Haptic and UI Update)
            AlertScreenWoken --> AmbientLowPower : 4000 ms WakeLock Expires
        }
    }

    TrackingForeground --> ServiceStopping : Stop Navigation Action Received
    ServiceStopping --> Idle : Partial WakeLock Released and stopForeground Invoked
    Idle --> [*]
```
