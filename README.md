# CAD 3D → Studio Video (Pro Studio v2.0)

A single-file, offline 3D video studio for CAD drawings. Drop a 2D drawing (DXF/DWG) or a
3D part (STEP/STL), and it builds a studio scene and renders an MP4 in the browser — no
server, no upload, no paid rendering farm.

- **Program**: `01-pgm/dwg_video_tool_pro_v2.0.html` (double-click; no install)
- **Sample**: `01-pgm/samples/floorplan-2room.dxf` — a synthetic 2-room plan (WALL / DIM /
  TEXT layers), safe to publish
- **Evidence**: `evidence/` — screenshots and an exported 2.00 s 1080p MP4 produced by the tool
- **Run**: Chrome or Edge on a desktop. The file works from `file://`.

## What it does

| Step | Function |
|---|---|
| 1. Open a drawing | DXF · DWG · STEP · STP · STL. Layers are classified as wall / solid / line / excluded and extruded with a height and thickness. |
| 2. Camera & 3D | Drone orbit · fly-by · turntable, auto framing, 8–30 s clips at 24/25/30 fps, detail panel for units (mm/cm/m), wall height, solid thickness, FOV, altitude, rotation, collision/framing check. |
| 3. Look | 6 themes (Studio, Dark Metal, **Semiconductor Gold**, Blueprint, Architectural Sunset, Original) and 4 IBL studio presets (Softbox, Dark Luxury, Golden Hour, Cyber Neon) with reflection, clearcoat, exposure and studio-ring controls. |
| 4. Produce | ① AI live-action (first-frame PNG + English prompt → Google Flow) ② Blender bundle / Colab (free GPU) ③ instant in-browser MP4/WebM at 1080p. |
| 5. QA | Frame-accurate preview, ffmpeg ebur128 loudness QA for the AI route, log panel. |

## Verified behaviour (2026-12-06, headless Chromium + SwiftShader)

| Check | Result |
|---|---|
| Load with no network | OK — three.js r160, mp4-muxer 5.2.2 and webm-muxer 5.1.4 are embedded in the file |
| Sample "Black SUV" | Renders in the studio scene (`evidence/v2-suv.png`) |
| Own DXF (2 rooms) | 5 paths / 2 layers read, walls extruded (`evidence/v2-dxf-loaded.png`) |
| MP4 export | `evidence/export_test_dwgvideo_orbit_1080p.mp4` — H.264, 1920×1080, 24 fps, 2.00 s |
| DWG | File accepted and parsed (`AC1024` detected), conversion runs on a second button press |
| STEP / STP | Needs `vendor/occt-import-js/` next to the HTML (not shipped here) |
| Secrets | No hard-coded API key; the optional Gemini key stays in `localStorage` of that browser and is only sent to `generativelanguage.googleapis.com` |

## Licence and attribution

three.js (MIT), mp4-muxer (MIT), webm-muxer (MIT) — attribution is kept in the file header.
DWG conversion uses libredwg-web (loaded from CDN, or `vendor/libredwg-web/`).

## 5-part set

| Part | Location |
|---|---|
| ① working program | `01-pgm/` |
| ② standard prompts | `02-standard-prompts/` |
| ③ user guide | `03-user-guide/` |
| ④ technical specification | `04-tech-spec/` |
| ⑤ secure sample data | `05-secure-data/` |
