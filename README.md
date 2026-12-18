# VR Video Ring (WebXR, single `index.html`)

A single-file WebXR page for the **PICO 4** headset that plays up to 16 MP4 videos on **curved screens arranged in a 360° ring** around the viewer. Each screen has its own controls, a filename label, and a control panel is available inside VR. Opened in Wolvic or the PICO browser, **Enter VR** switches the browser page into real immersive mode.

- Current version string in the page: `2026-12-10 · build 22` (shown next to the title in the menu)
- Hosting: static file on Cloudflare (HTTPS is required for WebXR)
- Library: three.js **r128** from cdnjs (`https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js`)
- No build step, no other files

## How to use this file in a new chat

1. Open a new chat and paste the **Prompt** section below (everything between the two horizontal rules).
2. If you still have `index.html`, attach it too and say what you want changed. The code is the source of truth; the prompt is for rebuilding it from scratch.
3. Mention the version string you currently have deployed, so you can confirm the new deploy took effect.

Working style preference: for small changes, give snippets to paste rather than a regenerated full file. Give the full file when asked.

---

## Prompt

Build one self-contained `index.html` (HTML, CSS and JavaScript in one file) for a WebXR video viewer on a PICO 4 headset, opened in Wolvic or the PICO browser. Load three.js r128 from cdnjs with a `<script>` tag. No build tools. Use typographic punctuation (’ “ ” −) in all visible text.

### Core behaviour

- Show up to **16 videos** as screens in a ring around the viewer. The ring holds **8 screens at zoom 1.0** and closes the full 360°. Zooming out makes the screens smaller and opens more slots (at 0.5× it holds 16). Adding a video beyond what fits at the current zoom automatically lowers the zoom just enough to fit.
- Screens are **curved** (optional checkbox "Curved screens", on by default). Make each screen a `PlaneGeometry(w, h, 48, 1)` and bend the vertices onto a cylinder around the viewer: `x' = R·sin(x/R)`, `z' = R − R·cos(x/R)`, with `R = RADIUS`.
- Constants: `MAX = 16`, `BASE = 8`, `W = 2.4` m, `H = W·9/16`, `EYE = 1.5` m, `STEP = 2π/BASE`, `RADIUS = W / (STEP − 0.026)` (about 3.16 m, so neighbours almost touch with a seam of about 1.5°), `BAR = 0.6`.
- Placement: put all screens in a `ring` group. Screen `i` of a row goes at angle `a = i · 2π / slots`, where `slots = floor(BASE / zoom)` (so every neighbour, including the last-to-first seam of a full row, has the same spacing; the gap between screens varies smoothly with zoom but never goes below about 0.026·zoom rad), position `(sin a · R, eyeY, −cos a · R)`, rotation `y = −a` (so it faces the centre). Screen 0 is straight ahead and each new video attaches next to the previous one on the right.
- Zoom `zoom` scales both screen size and slot spacing: geometry uses `W·zoom`, `H·zoom`. `maxZoom = min(2.5, BASE / screens.length)`, minimum zoom 0.5. Rebuild geometries whenever zoom, curve setting or screen count changes.
- Videos: a `<video>` element per screen (`loop`, `muted`, `playsInline`, `crossOrigin='anonymous'`) used as a `THREE.VideoTexture` on a `MeshBasicMaterial`. Sources come from a **multiple file input** (no `accept` filter; blob URLs from `URL.createObjectURL`, revoke on remove) or from a textarea of addresses (one per line).
- **Sound:** a menu checkbox "Sound only from the screen in front" (on by default). When on, only the screen nearest to where the headset is facing (within about 60°, with a small hysteresis so it does not flicker at the seams) is audible; the others are muted. Each screen's Sound/Muted button decides whether that screen is allowed to make sound at all. New screens always start with the sound off (Muted); press Sound on a screen to allow it.
- **Auto-pause:** every frame, compute the dot product between the viewer's look direction and the direction to each screen. Pause screens with dot `< −0.3` (about 107° away) and resume them when they come back, unless the user paused that screen manually.

### Under each screen (all drawn on canvas textures, curved with the screen)

1. A **filename label** strip: canvas 1024×64, size `W·zoom × W·zoom/16`. Show only the last path segment (decode URI components) and cut with "…" if wider than 990 px.
2. A **control bar**: canvas 1280×128, plane `W·zoom·BAR·1.25 × W·zoom·BAR/8`, placed below the label. Cells in canvas pixels: `0–128` −10 s, `128–256` play/pause (draw a triangle or two bars), `256–384` +10 s, `384–512` Sound/Muted toggle, `512–640` ◀ move the screen one slot left, `640–768` ▶ move it one slot right (swaps with the neighbour and wraps around the ring; the list order follows), `790–1130` seek bar with a filled progress and a "m:ss / m:ss" time text beneath, `1152–1280` red ✕ that removes the screen. Redraw about every 250 ms or when its state changes. Hit-testing uses the raycast hit's `uv.x · 1280`.
3. Clicking or pointing at the video itself toggles play/pause.

### Auto-rotate and zoom

- `AutoRotate` toggles continuous rotation of the whole `ring` group. Direction CW/CCW (clockwise as seen from above: `ring.rotation.y −= cw · speed · π/180 · dt`). Speed range **1–60 °/s**, default 10; steps of 1 up to 10, then steps of 5.
- Zoom buttons change `zoom` by 0.1 (page) or 0.15 (VR panel).

### Page UI (outside VR)

- **Left side menu** (width `min(380px, 100%)`, dark theme `#10151c` / panel `#1a222d` / accent `#3ec6a8`): title with the version string, short help text, "Curved screens" checkbox, file input, address textarea with an "Add addresses" button, a count line such as `8 of 16 screens · ring fits 11 at 0.7× zoom`, a list of loaded videos each with a Remove button, **Enter VR**, **Hide menu**, a message area, then status lines (page address, Secure context, WebXR, Immersive VR) and a debug line (`Frames: N`, VR flags, last error).
- **Floating bar at the bottom centre:** Enter VR, AutoRotate / Pause rotate, Clockwise / Anticlockwise, Slower, a `speed°/s · zoom×` readout, Faster, Zoom −, Zoom +. A **Menu** button at the top left appears when the menu is hidden.
- **Flat preview** when not in VR: drag to look around (`camera.rotation.order = 'YXZ'`), click a control or screen to use it (ignore clicks that were drags), mouse wheel changes the field of view between 30° and 110°.

### Entering and leaving VR

- `navigator.xr.requestSession('immersive-vr', { optionalFeatures: ['local-floor'] })`. If that throws, retry with no options. If `local-floor` was not granted, use reference space `local` and set `eyeY = 0`.
- Allow entering VR with no videos loaded. If `navigator.xr` is missing, say so, and say "use https://" when `isSecureContext` is false.
- Keep **your own flag `inXR`** (true after `setSession`, false at the start of the `end` handler). Use it everywhere instead of `renderer.xr.isPresenting`.
- On session `end`: reset `eyeY`, re-layout, show the menu, reset the camera (`position (0, EYE, 0)`, identity quaternion, scale 1, fov 70, aspect, projection), resume unpaused videos, and about 150 ms later: clear `renderer.xr.isPresenting` if still true, call `renderer.setFramebuffer(null)` (if present), `renderer.setRenderTarget(null)`, bind the default GL framebuffer, `renderer.state.reset()`, restore pixel ratio and size, then `renderer.setAnimationLoop(null)` and `renderer.setAnimationLoop(frame)`.

### Inside VR

- **Controllers:** use `renderer.xr.getController(0)` and `(1)`, each with a green ray line (hidden until `connected`). On `select`, raycast from the controller (origin from `matrixWorld`, direction −Z) against the screens, control bars and panel.
- **Thumbstick** (read `gamepad.axes` of each input source, taking the larger of axes `[2]/[3]` and `[0]/[1]`): X turns the ring, Y raises or lowers it (limit ±1 m). **Hold grip (`buttons[1]`) and push the stick up or down** for continuous zoom. **A/X (`buttons[4]`)** toggles AutoRotate. **B/Y (`buttons[5]`)** exits VR. Use edge detection for the buttons.
- **Auto-hide:** only the VR control panel hides, after `PANEL_TIMEOUT = 8` s without a press (the timer holds while a controller ray is aimed at it). It is shown again, placed about 1 m in front of where the viewer faces at waist height and turned toward them, by the grip button, a thumbstick click, or a trigger pull at empty space, and it appears when VR starts. The control bars and filename labels stay visible.
- **Control panel** visible only in VR: a single row, canvas 1280×128, plane 1.25 × 0.125 m, position `(0, eyeY − 0.8, −1.0)`, `rotation.x = −0.6`. Ten cells of 128 px: Auto (highlighted green when on), CW/CCW, Speed −, Speed +, Zoom −, Zoom +, Vol − and Vol + (master volume, steps of 10 %), a readout (speed, zoom and volume, not a button), red Exit. The page menu also has a Volume slider; every video's `volume` is set from the master value each frame. Redraw only when something changes.

### Robustness requirements (learned the hard way)

- Wrap each frame in `try/catch`; on error store the message and still call `renderer.render`.
- **Never read `session.inputSources` unless `inXR` is true.** After a session ends, three.js r128 still returns the ended session from `getSession()`, and reading its controllers throws "not iterable" every frame, which stops the scene being drawn and makes the flat window look frozen.
- Add a watchdog `setInterval` (500 ms) that restarts the animation loop if the frame counter has not advanced while not in VR.

---

## Pool, Shuffle and Pin (current behaviour; overrides the ring description above where they differ)

- There is a **pool** of videos (up to `MAX = 100`) and a list of **active screens**. The ring shows `floor(BASE / zoom)` screens (8 at zoom 1, 16 at zoom 0.5, 3 at zoom 2.5); the rest wait in the pool. Changing zoom, adding or removing a video all go through `applyZoom()`, which sends excess screens back to the pool (unpinned first), fills free slots from the pool at random, resizes and re-places every screen, and refreshes the menu list.
- **Shuffle** (VR panel cell, page button): every unpinned screen goes back to the pool and its slot is refilled with a random pool video. **Pinned screens keep their slot and keep playing.**
- **Pin:** a Pin / Pinned cell on each control bar (cell `1024–1152`; the control bar is 1664 px wide, 13 cells of 128: −10 %, −5 %, play/pause, +5 %, +10 %, Sound, ◀, ▶, Pin, then the seek bar `1180–1520` and ✕ at `1536–1664`), and a Pin / Unpin button in the menu list.
- **Remove / ✕** sends a video back to the pool (it is not deleted) and refills the slot with another pool video if there is one.
- **Blob URLs must stay alive while a video sits in the pool.** Revoking the address when a screen goes back to the pool makes that video black the next time it is shown (the bug that made some files unusable after Shuffle). `disposeScreen` therefore never revokes.
- **Rows (1–3):** each row is a full ring of `floor(BASE / zoom)` slots, so capacity is slots × rows. Screen `i` is in row `floor(i / slots)`: rows are centred on eye level (1 row at 0; 2 rows at +0.5 and −0.5 pitch, upper row filled first; 3 rows at 0, +1 and −1 pitch = middle, top, bottom) (`rowPitch = screen height + filename strip + control bar + gap`, scaled by zoom). The ◀ ▶ buttons wrap inside the screen's own row. Set with the Rows button in the floating bar or the Rows cell on the VR panel (cycles 1 → 2 → 3).
- **Eye height:** `eyeY` is the viewer's real head height, read from the headset about 20 frames after VR starts (`calibrateEye()`, also run by the Eye cell on the VR panel); before that, and in the flat view, it is 1.5 m (0 when there is no `local-floor`). The middle of each screen (not the strip and bar below it) sits at `eyeY`.
- VR panel (twelve cells of 120 px, canvas 1440 px, plane 1.4 m): Auto, CW/CCW, Speed −, Speed +, Zoom −, Zoom +, Vol −, Vol +, Shuffle, Rows, Eye, Exit. Control bar skip buttons jump by 10 % or 5 % of the video length (four buttons: −10 %, −5 %, +5 %, +10 %; 10 s / 5 s if the length is unknown).

## Row distribution and zoom modes (build 14; overrides the placement rules above where they differ)

- **Equal rows:** with `rows` set to R and n videos on screen, `used = min(R, n)` rows are used and each gets `floor(n / used)` screens, the first `n % used` rows getting one extra (6 videos in 2 rows: 3 + 3; 5 videos: 3 + 2). Row `k`'s screens are placed at angles `(j − (count − 1) / 2) · 2π / slots`, i.e. centred straight ahead, so a row with a different count is staggered half a slot against the next row. Vertical offsets are centred on eye level (1 row: 0; 2 rows: +0.5 and −0.5 pitch; 3 rows: 0, +1, −1). The ◀ ▶ buttons wrap inside the screen's own row (found from `rowCounts()`).
- **Zoom mode** (button in the floating bar): **Distance** (default) keeps the screens at their normal size and sets the ring radius to `RADIUS / zoom`, so zooming moves the screens closer or farther (the curve of each screen follows that radius); **Size** keeps the radius and scales the screens by `zoom`. The angular size and the slot count `floor(BASE / zoom)` are identical in both modes. Helpers: `sizeZ()` (scale of the screens) and `ringRadius()`.

## Background photo slideshow (build 17; does not touch the video ring)

- A `bgGroup` (not part of `ring`, so it does not turn with the ring) holds two cross-fading layers. Ordinary photos go on an inward-facing open cylinder of radius 14 m, three mirrored copies round the circle (each 120°; height = arc / aspect, capped at 14 m and cropped); photos with aspect ≥ 1.9 are treated as 360° panoramas and go on an inward-facing sphere of radius 40 m. Geometries are flipped with `geometry.scale(-1, 1, 1)` so a normal front-face material shows the inside.
- Photos are shrunk through a canvas before becoming textures (width limit by the quality select: Standard 2048 / panoramas 4096, High 4096 / 8192, Maximum = original, always capped by `renderer.capabilities.maxTextureSize`; smoothing quality high; High and Maximum use mipmaps and anisotropic filtering); only the two layers' textures exist at a time. Sources: file input (blob URLs) or addresses (need CORS, `crossOrigin = 'anonymous'`), up to 200.
- Timer `bgInterval` (seconds per photo, default 15, minimum 3), `bgDim` brightness 10–100 % (default 50), checkboxes `bgOn`, `bgShuffle`, `bgSpin` (slow revolve of the backdrop, `BG_SPIN` = 0.02 rad/s). The cross-fade eases opacity each frame (about 0.7 s time constant). The backdrop is centred on `eyeY` and drawn first (`renderOrder = -1`, `depthWrite = false`).
- The controls are in the page menu only, so set them before entering VR; the slideshow keeps running by itself inside VR.
- **Two rows (default layout, select `bgLayout`):** two tracks (`bg.tracks`), each with two cross-fading layers. Track 0 is the upper row, track 1 the lower row; they meet at eye level with no gap and the videos overlay them. Ordinary photos are cylinder bands (radius 14 m, 14 m high, so each row reaches 45° above or below eye level; the tile is repeated `copies = round(2π·14 / (14·aspect))` times, mirrored). A panorama (aspect ≥ 1.9) uses a hemisphere of radius 40 m: the upper row shows the top half of the image and the lower row the bottom half, and `makeTex(src, half)` crops that half before upload to save memory. Each track changes on its own timer, the lower one half an interval later (`timer = −interval / 2` at the start); `pickIndex` avoids showing the same photo in both rows when there are three or more. Switching layout reloads the current slides for the new crop. "One wall" uses track 0 only with the full image (sphere, or three mirrored cylinder copies).
- **Photo height:** `bg.y` offsets the backdrop vertically (`bgGroup.position.y = eyeY + bg.y`), limited to ±`BG_Y` (8 m). In VR the thumbstick whose `handedness` is `right` moves the photos (Y axis) while the other one moves the ring of videos; X on either turns the ring; grip + Y still zooms.

## Deployment (Cloudflare)

- Put `index.html` alone in a folder and upload it as a static site (Workers & Pages → Create application → Pages / drag and drop your files). Redeploy by creating a new deployment with the updated folder, or from the command line: `npx wrangler pages deploy . --project-name <project>`.
- After deploying, reload twice in the headset browser (it caches pages) and check that the version string next to the title matches.
- WebXR needs a secure origin. Plain `http://` addresses cannot start VR. For desk testing, use `npx serve -l 4001 .` plus `adb reverse tcp:4001 tcp:4001`, then open `http://localhost:4001` in the headset (localhost counts as secure).

## Known limits

- **Wolvic's own upload dialog** lists only files it downloaded itself, so large local videos may not appear in its picker. The PICO browser's picker is worth trying. The fallback is HTTPS addresses (the server must send CORS headers, for example `npx serve --cors`, plus a tunnel such as `cloudflared`).
- File pickers cannot open inside VR, so add videos before entering VR (you can still remove screens in VR).
- Decoding many videos at once is heavy for the headset; test with your real clips. Videos behind the viewer are paused automatically.
- iOS Safari does not offer immersive VR, so on an iPhone only the flat preview works.

## Test checklist

1. Menu title shows the expected version; status lines say Secure context: yes, WebXR: available, Immersive VR: supported.
2. Add 1, then several videos; each new one lands next to the previous. With 8 the ring closes with no large gap.
3. Add more than 8; the ring zooms out to fit, and the count line shows how many fit at the current zoom.
4. In the flat view: drag, click controls, wheel, AutoRotate, direction, speed, zoom.
5. Enter VR: ray and trigger work on bars and panel; thumbstick turns the ring; grip + stick zooms; A/X toggles rotation; B/Y and the Exit button leave VR.
6. After leaving VR, the flat view still updates (mouse-look works, new videos appear, Frames keeps rising, no Error line).

## Version history

- Started as a Unity APK plan; changed to a WebXR page for quick iteration.
- Single screen → playlist → ring of screens → add/remove screens with per-screen controls.
- Fixed ring placement (fixed slots so new videos attach beside the last one), closed the 360° gap, curved screens, smaller control bars, single-row VR panel, filename labels.
- AutoRotate with direction and speed (1–60 °/s), zoom (page buttons, VR panel and grip + thumbstick), up to 16 videos with zoom-out making room.
- Build 22: two-row photo layout has no gap: the upper and lower photo rows meet at eye level and the videos overlay them; each row has its own photo and timer (half an interval apart).
- Build 21: photo layout option, "Two rows" (default): the photos are shown above and below a clear band around the videos instead of behind them (panoramas as an upper and a lower slice of the sphere, ordinary photos as two cylinder bands); "One wall" keeps the old look.
- Build 20: sharper photos (quality select: Standard 2048/4096, High 4096/8192 default, Maximum = original up to `maxTextureSize`; high-quality canvas downscale, mipmaps + anisotropy), the faded-out photo's texture is freed, and a VR sharpness select (framebuffer scale 1 / 1.25 / 1.5, applied when VR starts).
- Build 19: the background photos can be moved up or down too (±8 m, `BG_Y`): right thumbstick in VR, Photo height slider and Reset in the page menu. The left thumbstick keeps moving the videos (`handedness` decides).
- Build 18: the whole ring of videos can be moved up or down by ±3 m (`RING_Y`) with the thumbstick in VR (no grip held), a Ring height slider and Reset in the page menu, and Ring ▲ / Ring ▼ buttons (0.25 m steps), so it can be moved out of the way of the background photos.
- Build 17: background photo slideshow behind the video ring (page menu section: add photos by file or address, timer, shuffle, brightness, slow revolve, next, clear).
- Build 16: both skip sizes are buttons on every control bar (−10 %, −5 %, +5 %, +10 %), replacing the page drop-down; the bar is 13 cells wide.
- Build 15: sound is off by default for every new screen; skip step selectable (5 % or 10 %).
- Build 14: videos are spread equally over the rows and each row is centred straight ahead (rows with a different count are staggered); zoom option "Distance" (default) moves the ring closer or farther instead of scaling the screens.
- Build 13: screens are centred on the real eye height measured from the headset (Eye cell recalibrates), and multiple rows are centred on eye level instead of starting at it.
- Build 12: screens in a row are placed at `2π / slots` steps so the spacing is equal everywhere, including the seam between the last and first screen, at every zoom.
- Build 11: option for 1 to 3 rows of screens (stacked rings), Rows button and VR panel cell.
- Build 10: pool of videos with Shuffle, Pin per screen (kept in place during Shuffle), fixes for blob URLs revoked while in the pool, new screens not sized or placed, stale menu list, and zoom limit depending on the pool size.
- Build 9: master volume (0–100 %, steps of 5) with a slider in the page menu and Vol −/+ buttons on the VR panel (panel is now ten cells, 1280 px, 1.25 m wide; the readout shows speed, zoom and volume).
- Build 8: sound follows the viewer's gaze (menu option, on by default).
- Build 7: ◀ ▶ buttons on each control bar reorder the screens in VR (bar widened to 1280 px). Panel auto-hide is the user's own version: the VR panel hides after 8 s of inactivity (not while aimed at), reappears in front of the viewer on grip, thumbstick click or a trigger pull at empty space.
- Build 5: fixed the frozen flat view after leaving VR (controllers of the ended session were being read every frame); added a version stamp, frame counter, VR flags and a render watchdog.

## Ideas not built yet

- Remember the playlist (addresses) between visits.
- A mode for fisheye / 180° / 360° clips and stereo (side-by-side) video.
- A switch to turn auto-pause off, or a stricter cutoff for many videos.
- Hide the debug lines once everything is stable (keep the version stamp).
- Native Unity APK if the web version hits limits (local file access, decoding performance, store distribution).
