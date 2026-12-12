# SimpleRoute Architecture

## 1. System Overview and Core Goals

SimpleRoute is a turn-by-turn cycling navigation app for Wear OS smartwatches (API 30+) with an Android companion app. It consumes BRouter GPX routes generated with OsmAnd turn instruction mode (`turnInstructionMode = 3`).

### Architectural Goals

- Standalone and Offline-First: Once a route is loaded, navigation runs entirely on-device — no paired phone, cellular network, or Bluetooth connection required.
- OLED and Battery Preservation: The watch UI enforces true black backgrounds (#000000) for OLED power reduction. In ambient mode, rendering drops to 0.1 Hz via `AmbientLifecycleObserver`; the screen stays dimmed until approaching turn cues trigger wake events.
- Rider Tactile Safety: Glanceable visuals are paired with distinct vibration cadences via Android `VibratorManager` with `USAGE_ALARM` attributes, ensuring reliable cue recognition over road vibration without continuous gaze on the wrist.

---

## 2. Module Decomposition and Responsibilities

The codebase is organized into three Gradle modules:

```
SimpleRoute
|-- :core    (Shared models, parser, and UI components)
|-- :wear    (Wear OS standalone navigation application)
\-- :mobile  (Android companion application for ingestion and route transfer)
```

### Module `:core`

The `:core` module is an Android library with reusable domain entities, file parsing, and canvas-based map composables shared across both platforms.

- Domain Models:
  - `Route`: Root data model with metadata, track points, turn cues, waypoints, total distance, and elevation profile boundaries.
  - `TrackPoint`: Geo-coordinate (latitude, longitude, elevation, cumulative distance) with Haversine distance and bearing utilities.
  - `TurnCue`: Turn instruction with offset index in the trackpoint array, turn type, turn angle, text description, and distance from route start.
  - `TurnType` and `ManeuverCategory`: Turn classifications (Left, Right, Roundabout, U-Turn, Straight) with associated millisecond haptic pulse patterns and default angles.
  - `WayPoint`: Named points of interest categorized as start, finish, or intermediate stops.
  - `RouteBounds`: Geographic bounding box with aspect-ratio-preserving coordinate projectors for Compose Canvas rendering.
- GPX Parser (`GpxParser`):
  - Stream-based SAX XML parser hardened against external entity expansion (XXE).
  - Parses `<trkpt>` track sequences, `<rtept>` route cues with extensions, and `<wpt>` waypoints.
  - Computes cumulative distance, total ascent/descent, and min/max elevations in a single sequential pass.
- Shared Compose Components:
  - `RouteOverviewMap`: Hardware-accelerated 2D canvas polyline renderer with directional flow chevrons, intermediate waypoints, and displaced start/finish badges for overlapping out-and-back tracks.
  - `FullElevationProfileView`: Downsampled elevation chart with smooth path rendering, vertical gradient fills, and distance/elevation scale markers.

### Module `:wear`

The `:wear` module is the standalone Wear OS app responsible for active route tracking, location processing, tactile alerting, and UI display.

- Foreground Navigation Service (`NavigationService`):
  - Ongoing foreground service holding a partial wake lock to prevent CPU sleep during tracking.
  - Receives high-accuracy 1 Hz location updates via Google Play Services `FusedLocationProviderClient`.
  - Coordinates the navigation engine, haptic manager, and system screen wake locks.
- Navigation Engine (`NavigationEngine`):
  - Tracks progress along the route trackpoint array using a sliding window Euclidean nearest-point projection.
  - Computes cross-track error (off-route distance), remaining distance, and remaining time based on current speed.
  - Applies a dynamic 10-second alert rule: warning distance = `effectiveSpeed * 10s` clamped to 25–90 m (speed defaults to 4.5 m/s below 1.0 m/s).
  - Emits `AlertEvent` exactly once per turn cue offset.
- Haptics Engine (`HapticManager`):
  - Translates `TurnType` into tactile patterns with alternating off/on timings:
    - Turn Left: Single weighted pulse [0, 500]
    - Turn Right: Two rapid tap pulses [0, 150, 100, 150]
    - Roundabout: Three-pulse rolling cadence [0, 100, 80, 100, 80, 250]
    - U-Turn: Rapid alarm flutter [0, 80, 50, 80, 50, 80]
    - Straight: Single crisp tap [0, 120]
  - Dispatches waveforms at maximum amplitude (255) using `VibrationAttributes.USAGE_ALARM` or `AudioAttributes.USAGE_ALARM` to guarantee execution in background and ambient states.
- Power and Display Management:
  - `AmbientLifecycleObserver` handles ambient mode transitions, switching views to high-contrast monochrome outlines and reducing recomposition to 0.1 Hz.
  - Wake-on-Alert acquires a temporary `SCREEN_BRIGHT_WAKE_LOCK` with `ACQUIRE_CAUSES_WAKEUP` for 4 seconds when a turn cue alert triggers.
- Wear OS UI (`NavigationScreen`, `RouteOverviewScreen`, `RouteListScreen`):
  - Toggleable navigation displays: Mode A (vector turn arrow with remaining distance and street label) and Mode B (bearing-up breadcrumb route trail).
  - Docked dynamic elevation horizon showing 500 m behind and 1500 m ahead of the rider.
- Route Ingestion and Storage:
  - `RouteRepository`: Centralized route storage in the app private files directory (`filesDir/routes/`) with path traversal protection, sanitization, and pre-seeded bundled routes.
  - `WatchDataLayerListenerService`: Background service listening on Wearable DataLayer channel `/gpx-transfer` for routes streamed from the companion phone.
  - `GpxWebServer`: Embedded Ktor CIO HTTP server on port 8080 with PIN authentication for direct Wi-Fi browser uploads when no phone companion is used.

### Module `:mobile`

The `:mobile` module is an Android phone companion app (Jetpack Compose Material 3) for ingesting, inspecting, and transferring GPX files to the watch.

- Intent Handling and File Ingestion:
  - Intercepts incoming GPX files via Android share sheets (`Intent.ACTION_SEND`, `Intent.ACTION_VIEW`) and the system document picker (`ActivityResultContracts.OpenDocument`).
  - Resolves file descriptors, sanitizes names, and validates content length.
- Route Inspection and Preview:
  - Parses route data on an IO dispatcher using `:core` `GpxParser`.
  - Presents interactive statistics, full canvas route preview (`RouteOverviewMap`), and elevation profile (`FullElevationProfileView`).
- Wearable DataLayer Transfer:
  - Discovers connected Wear OS watches via Google Play Services `NodeClient`.
  - Opens a binary streaming channel via `ChannelClient` (`/gpx-transfer/<fileName>`).
  - Streams raw GPX bytes to the watch file system with error reporting and progress status.

---

## 3. Data Flow and State Management

SimpleRoute relies on Kotlin Coroutines and StateFlow to maintain a reactive, unidirectional data flow across components (see the architecture diagram in section 4).

### State Components

- `NavigationStateHolder`:
  - Application-scoped singleton decoupling `NavigationService` from the UI layer.
  - Exposes `navigationState: StateFlow<NavigationState>` with the active route, rider coordinates, speed, bearing, distance remaining, distance to next cue, off-route cross-track error, and next turn cue.
  - Exposes `alertWakeEvents: SharedFlow<AlertEvent>` for single-shot screen wake and turn prompt actions.
  - Exposes lifecycle controls (`startNavigation`, `stopNavigation`) encapsulating foreground service intents.
- Route Repository Flow:
  - `RouteRepository.routeFilesFlow: StateFlow<List<File>>` notifies the route selection screen when new GPX files arrive via Wi-Fi or DataLayer.

---

## 4. Architecture Diagram

```mermaid
flowchart TD
    subgraph MobileApp ["Mobile Companion App (:mobile)"]
        UI_M["Mobile UI (Compose Material 3)"]
        Picker["File Picker & Intent Handler"]
        Sender["Wearable ChannelClient Sender"]
        UI_M --> Picker
        Picker --> Sender
    end

    subgraph CoreLib ["Core Shared Library (:core)"]
        Parser["GpxParser (SAX XML)"]
        Models["Domain Models (Route, TrackPoint, TurnCue)"]
        MapComp["RouteOverviewMap Composable"]
        ElevComp["FullElevationProfileView Composable"]
    end

    subgraph WearApp ["Wear OS Application (:wear)"]
        subgraph Ingestion ["Ingestion Subsystem"]
            DLService["WatchDataLayerListenerService"]
            WebServer["GpxWebServer (Ktor CIO :8080)"]
            Repo["RouteRepository (Storage: filesDir/routes)"]
            DLService --> Repo
            WebServer --> Repo
        end

        subgraph EngineSubsystem ["Navigation Core"]
            GPS["FusedLocationProviderClient (1 Hz)"]
            NavService["NavigationService (Foreground Service)"]
            Engine["NavigationEngine (Euclidean Projection)"]
            Haptics["HapticManager (VibratorManager USAGE_ALARM)"]
            Wake["PowerManager (Screen Wake-on-Alert)"]

            GPS --> NavService
            NavService --> Engine
            Engine --> Haptics
            Engine --> Wake
        end

        subgraph StateManagement ["State & Communication"]
            StateHolder["NavigationStateHolder (StateFlow & SharedFlow)"]
            Engine --> StateHolder
        end

        subgraph Presentation ["Wear OS UI (Compose for Wear OS)"]
            NavScreen["NavigationScreen (Mode A / Mode B)"]
            OverviewScreen["RouteOverviewScreen"]
            ListScreen["RouteListScreen"]

            StateHolder --> NavScreen
            Repo --> ListScreen
            Repo --> OverviewScreen
        end
    end

    Sender -. Bluetooth / DataLayer Channel .-> DLService
    Picker --> Parser
    Parser --> Models
    UI_M --> MapComp
    UI_M --> ElevComp

    Repo --> Parser
    OverviewScreen --> MapComp
    OverviewScreen --> ElevComp
    NavScreen --> Models
```
