# GPX Ingestion and Route Transfer Pipeline

This document covers the GPX ingestion architecture, route data contracts, transfer pathways, and storage management in SimpleRoute.

---

## 1. GPX Route Contract

SimpleRoute requires standard GPX 1.1 files with routing hints for turn-by-turn cycling navigation. The canonical source is BRouter-web with turn instructions enabled.

### 1.1 BRouter Format and Turn Instruction Mode
- Files are expected with `turnInstructionMode = 3` (OsmAnd mode).
- In this mode, BRouter outputs both the high-resolution breadcrumb trail (`<trk>`) and explicit turn cues (`<rtept>`) in the same GPX document.
- Waypoints (`<wpt>`) are parsed when present to identify named destinations, start/finish points, or user markers.

### 1.2 Track Point Parsing and Distance Calculation
The parser processes track points sequentially from `<trk>` -> `<trkseg>` -> `<trkpt>`:
- **Attributes**: Latitude (`lat`) and longitude (`lon`) parsed from XML attributes as 64-bit floats.
- **Elevation**: Extracted from child element `<ele>`; defaults to 0.0 if omitted.
- **Cumulative Distance**: Point-to-point along the track array using the Haversine great-circle formula (Earth radius constant: 6,371,000 m). Each point records its total distance from route origin in meters.
- **Elevation Statistics**: Positive elevation differences accumulate into total ascent, negative into total descent; min/max elevations are tracked during parsing.
- **Security**: The SAX parser factory disallows external entity resolution (XXE) and external DTD loading. Text content buffers cap at 16,384 characters per node.

Example track point XML structure:
```xml
<trk>
  <name>Brendstrup - Aarhus</name>
  <trkseg>
    <trkpt lat="56.18312" lon="10.15543">
      <ele>72.5</ele>
    </trkpt>
    <trkpt lat="56.18345" lon="10.15589">
      <ele>73.0</ele>
    </trkpt>
  </trkseg>
</trk>
```

### 1.3 Turn Cue Parsing and Offset Mapping
Turn maneuvers are extracted from `<rtept>` elements:
- **Turn Code (`<turn>`)**: BRouter mnemonic for the maneuver:
  - Left: `TL` (Turn Left), `TSLL` (Slight Left), `TSHL` (Sharp Left), `KL` (Keep Left).
  - Right: `TR` (Turn Right), `TSLR` (Slight Right), `TSHR` (Sharp Right), `KR` (Keep Right).
  - Special: `RNDB` (Roundabout), `TU` (U-Turn), `C` (Continue straight), `UNKNOWN`.
- **Turn Angle (`<turn-angle>`)**: Relative heading change in degrees. If missing, defaults apply: -90 for `TL`, +90 for `TR`, 180 for `TU`, 0 for `C` and `RNDB`.
- **Offset Index (`<offset>`)**: Zero-based index of the target track point in the `<trkpt>` array.
  - Cues are sorted by offset; each cue's distance from route start comes from the corresponding track point's cumulative distance.
  - Clamping (`coerceIn(0, lastIndex)`) protects against corrupted or out-of-bounds offsets.
- **Description (`<desc>`)**: Human-readable instruction shown on the watch turn card.

Example route point XML structure:
```xml
<rtept lat="56.18345" lon="10.15589">
  <desc>Turn left onto Brendstrupvej</desc>
  <extensions>
    <turn>TL</turn>
    <turn-angle>-88.0</turn-angle>
    <offset>1</offset>
  </extensions>
</rtept>
```

### 1.4 Waypoint Parsing
Waypoints are parsed from `<wpt>` tags into `WayPoint` objects with fields `name`, `lat`, `lon`, `ele`, `type`, and `desc`. Waypoints whose `type` or `name` matches `from`/`start` (isStart) or `to`/`end`/`goal`/`finish` (isEnd) are highlighted in companion previews and watch summaries.

---

## 2. Route Transfer Pathways

Three independent pathways ingest GPX routes onto the watch. In all cases files end up in watch internal storage, fully usable offline (see the sequence diagrams in section 4).

### 2.1 Primary Pathway: Wearable ChannelClient
Transfers GPX files from the companion phone to the watch over Bluetooth or Wi-Fi peer-to-peer via the Google Play Services Wearable Data Layer.

1. **Companion Selection**: The rider picks a GPX file via the document picker (`OpenDocument`) or shares a route to SimpleRoute from BRouter, OsmAnd, or a file manager (`ACTION_SEND` / `ACTION_VIEW`). The companion rejects files over the 10 MB transfer threshold and previews route geometry, distance, elevation profile, and waypoints before sending.
2. **Channel Opening**: The phone queries connected watch nodes via `Wearable.getNodeClient(context).connectedNodes`, targets the primary node, and opens a binary channel at `/gpx-transfer/{encodedFileName}`.
3. **Data Streaming**: The phone streams raw file bytes into the channel output stream and flushes on completion.
4. **Watch Reception**: `WatchDataLayerListenerService` (background listener) and `MainActivity` (foreground channel callback) both listen for channel opens with paths starting with `/gpx-transfer`. The watch reads all bytes, closes the channel, saves via `RouteRepository.saveRoute(fileName, bytes)`, and shows a confirmation toast.

### 2.2 Secondary Pathway: Embedded Ktor CIO HTTP Server
For standalone watch use without a phone, the watch hosts an internal web server over local Wi-Fi.

1. **Server Initialization**: From the watch Web Server screen, `GpxWebServer` starts an embedded Ktor CIO HTTP server on port 8080. A cryptographically secure 4-digit PIN is generated via `SecureRandom` and shown on the display.
2. **Radio Management**: A partial `WakeLock` with a 15-minute safety timeout prevents CPU sleep; a `WifiLock` in `WIFI_MODE_FULL_HIGH_PERF` mode keeps the Wi-Fi radio active; an explicit Wi-Fi network request is registered with `ConnectivityManager` so Wear OS does not fall back to Bluetooth proxy mode.
3. **LAN Addressing**: The server queries network interfaces (prioritizing `wlan0`) for the watch's local IPv4 address and shows the full access URL (e.g. `http://192.168.1.145:8080`) on screen.
4. **Web Interface and Endpoints**:
   - `GET /`: HTML page listing installed routes, with deletion controls and an upload form.
   - `POST /upload`: Multipart form with the 4-digit PIN and GPX file. Enforces a 5 MB per-file limit, validates the PIN against the ephemeral session PIN, and locks out further attempts for 60 seconds after five consecutive failed PIN submissions (brute-force defense). Verified files are written to the repository.
   - `POST /delete`: Form parameters with the PIN and target file name; deletes an existing route from the browser.
5. **Teardown**: On screen exit or toggle-off, the HTTP engine stops, locks are released, and network callbacks are unregistered.

### 2.3 Direct Pathway: Android Debug Bridge (ADB)
During development or manual provisioning, GPX files can be pushed directly to the app internal storage over USB or Wi-Fi debugging:

Push command pattern:
```bash
adb push route.gpx /sdcard/
adb shell run-as dk.jehaj.simpleroute cp /sdcard/route.gpx files/routes/
```

Target location:
`/data/data/dk.jehaj.simpleroute/files/routes/`

---

## 3. Route Storage and Repository Management

`RouteRepository` is the single source of truth for route file management on Wear OS.

### 3.1 Directory Structure
Routes are stored as separate `.gpx` files in the app internal files directory: `context.filesDir/routes/`. Because this is private internal storage: no runtime storage permissions are needed on Android 11+ (API 30+), other apps cannot inspect or alter stored routes, and all routes remain available offline.

### 3.2 Path Traversal and Sanitization
To prevent path traversal attacks during file upload or channel transfers:
- File names are sanitized through `sanitizeFileName`:
  - Path delimiters (`/` and `\`) are stripped.
  - Characters outside `[a-zA-Z0-9._-]` become underscores.
  - Leading dots are removed to prevent hidden files.
  - The `.gpx` extension is strictly enforced.
- Target paths are validated using canonical path comparison:
  ```kotlin
  val baseCanonical = routesDir.canonicalFile.toPath()
  val targetCanonical = file.canonicalFile.toPath()
  if (!targetCanonical.startsWith(baseCanonical)) {
      throw SecurityException("Path traversal attempt detected")
  }
  ```

### 3.3 Default Asset Seeding
On first launch, `ensureInitialRoutes()` checks the shared preferences key `initial_routes_seeded`. If no routes exist and seeding has not completed, it copies bundled sample GPX files (`assets/routes/*.gpx`) into `filesDir/routes/`.

### 3.4 Reactive File Listing and Memory Model
- `routeFilesFlow: StateFlow<List<File>>` emits the alphabetically sorted list of route files whenever a file is saved or deleted.
- Route models are not kept in RAM permanently. Large routes (thousands of track points) are parsed on demand in `loadRoute(file)` on `Dispatchers.IO` when selected for navigation or overview, preserving memory on Wear OS devices.

---

## 4. Transfer Sequence Diagrams

### 4.1 Phone-to-Watch ChannelClient Flow

```mermaid
sequenceDiagram
    autonumber
    actor Rider
    participant Phone as Mobile Companion App
    participant PlayServices as Wearable ChannelClient
    participant WatchListener as Watch Data Layer
    participant Repo as RouteRepository
    participant Disk as Internal Storage (files/routes)

    Rider->>Phone: Select GPX file or share via intent
    Phone->>Phone: Parse route preview and verify file size
    Phone->>PlayServices: Discover connected watch nodes
    Phone->>PlayServices: Open channel /gpx-transfer/{encodedFileName}
    PlayServices->>WatchListener: onChannelOpened event
    Phone->>PlayServices: Stream raw GPX bytes
    PlayServices->>WatchListener: Read stream from channel
    WatchListener->>Repo: saveRoute(fileName, bytes)
    Repo->>Repo: Sanitize filename and verify path security
    Repo->>Disk: Write GPX file to disk
    Repo->>Repo: Refresh routeFilesFlow
    WatchListener->>PlayServices: Close channel
    WatchListener->>Rider: Display confirmation toast
```

### 4.2 Wi-Fi Browser Upload Flow

```mermaid
sequenceDiagram
    autonumber
    actor Rider
    participant Watch as Wear OS Watch UI
    participant Server as GpxWebServer (Ktor CIO)
    participant Browser as Web Browser (PC or Phone)
    participant Repo as RouteRepository
    participant Disk as Internal Storage (files/routes)

    Rider->>Watch: Open Web Server screen
    Watch->>Server: start()
    Server->>Server: Generate secure 4-digit PIN
    Server->>Server: Acquire WakeLock and WifiLock
    Server->>Server: Request Wi-Fi and resolve local IPv4
    Watch->>Rider: Display URL and 4-digit PIN
    Rider->>Browser: Navigate to watch IP and port 8080
    Browser->>Server: GET /
    Server->>Repo: getRouteFiles()
    Repo->>Disk: List GPX files
    Server-->>Browser: Return HTML upload page and route list
    Rider->>Browser: Select GPX file and enter PIN
    Browser->>Server: POST /upload (multipart form)
    Server->>Server: Validate PIN and file size (under 5 MB)
    Server->>Repo: saveRoute(fileName, bytes)
    Repo->>Disk: Write sanitized GPX file
    Repo->>Repo: Update routeFilesFlow
    Server-->>Browser: Return success HTML page
```
