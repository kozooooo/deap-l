# big-L

Expo (SDK 54) app for Expo Go. Captures a photo every X seconds and uploads it to a backend,
switching between two routes with a toggle.

> Pinned to **SDK 54** to match the installed Expo Go. Expo Go ships one SDK at a time; a project
> on a newer SDK fails with *"Project is incompatible with this version of Expo Go"*.
> Check the SDK your Expo Go reports before bumping this.

## Run

```bash
bun install
bun run start        # QR code -> scan with Expo Go
bun run tunnel       # if your Wi-Fi isolates clients
```

Phone and computer must be on the same network. `localhost` on the phone is the phone —
set the backend URL to your machine's LAN IP with the **URL** button in the app.

## Backend contract

The backend is not built yet. It must expose two routes:

```
POST {baseUrl}/sample     # collect: store the frame, no inference
POST {baseUrl}/detect     # infer: run detection, return results
```

Both take `multipart/form-data`:

| field        | type   | value                                  |
| ------------ | ------ | -------------------------------------- |
| `image`      | file   | JPEG, resized to 640px wide (height follows ratio) |
| `deviceId`   | string | stable per install                     |
| `capturedAt` | string | ISO-8601 timestamp                     |
| `seq`        | string | monotonic counter, per session         |

Responses (JSON):

```jsonc
// /sample
{ "ok": true, "id": "abc123" }

// /detect
{ "ok": true, "ms": 42, "detections": [
  { "label": "person", "confidence": 0.91, "box": [12, 40, 220, 380] }
] }
```

The app shows `detections.length` and the top label in its status log. Any non-2xx is logged
with its status and body. Bounding boxes are carried in the contract but not drawn yet.

## How capture works

- The loop **self-schedules** — it never uses `setInterval`. Each cycle waits out the remainder
  of the interval after the capture finishes, so the interval is a floor and captures can
  never overlap.
- Capture and upload are decoupled. A single-flight uploader drains a queue capped at
  `MAX_QUEUE` (3); when the network falls behind, the **oldest frame is dropped** rather than
  growing an unbounded backlog of stale frames. Drops are counted and logged.
- Uploads **never retry**. For a frame stream a stale frame is worthless.
- Every cache file is deleted after upload — `expo-camera` writes one file per shot, which at
  1 fps would otherwise fill the cache directory fast.
- Frames are downscaled to 640px wide and re-compressed before sending.
- `skipProcessing` is left **off** on capture. It is faster, but returns frames with uncertain
  orientation — and since EXIF is stripped, a sideways frame would reach the detector sideways
  with no way to correct it.

## Expo Go constraint

**Capture is foreground-only.** Expo Go releases the camera when the app is backgrounded, so
the loop pauses on background and resumes on foreground (the header shows `paused`).
Capturing with the screen off or the app backgrounded would require a development build with
native work — it is not possible in Expo Go.

`expo-keep-awake` holds the screen on while the loop runs.

## Layout

```
App.tsx                       screen composition, permission gate, AppState wiring
src/config.ts                 tunables (interval choices, queue depth, target width…)
src/types.ts                  wire + log types
src/state/settings.ts         persisted baseUrl / mode / interval / deviceId
src/net/upload.ts             multipart POST, timeout, response summarizing
src/capture/useCaptureLoop.ts scheduler, bounded queue, counters, log
src/ui/                       Header, Controls, StatusLog, SettingsModal, theme
```

## Note on tooling

Bun is the package manager (`bun install`, `bunx expo install`). Node is only present as the
runtime Metro and the Expo CLI need.

Run commands from the project root — the Expo CLI infers the project from the working
directory, and running from inside `node_modules` makes it pick the wrong root.
