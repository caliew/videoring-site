# VR Video Ring (WebXR, single `index.html`)

A single-file WebXR page for the **PICO 4** headset that plays up to 16 MP4 videos on **curved screens arranged in a 360° ring** around the viewer. Each screen has its own controls, a filename label, and a control panel is available inside VR. Opened in Wolvic or the PICO browser, **Enter VR** switches the browser page into real immersive mode.

- Current version string in the page: `2026-12-10 · build 13` (shown next to the title in the menu)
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
- **Sound:** a menu checkbox "Sound only from the screen in front" (on by default). When on, only the screen nearest to where the headset is facing (within about 60°, with a small hysteresis so it does not flicker at the seams) is audible; the others are muted. Each screen's Sound/Muted button decides whether that screen is allowed to make sound at all. New screens start allowed when the option is on, and muted when it is off (then each Sound button works on its own, as before).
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
- **Pin:** a Pin / Pinned cell on each control bar (cell `768–896`; the bar is now 1408 px wide, 11 cells of 128, seek bar `920–1260`, ✕ at `1280–1408`), and a Pin / Unpin button in the menu list.
- **Remove / ✕** sends a video back to the pool (it is not deleted) and refills the slot with another pool video if there is one.
- **Blob URLs must stay alive while a video sits in the pool.** Revoking the address when a screen goes back to the pool makes that video black the next time it is shown (the bug that made some files unusable after Shuffle). `disposeScreen` therefore never revokes.
- **Rows (1–3):** each row is a full ring of `floor(BASE / zoom)` slots, so capacity is slots × rows. Screen `i` is in row `floor(i / slots)`: rows are centred on eye level (1 row at 0; 2 rows at +0.5 and −0.5 pitch, upper row filled first; 3 rows at 0, +1 and −1 pitch = middle, top, bottom) (`rowPitch = screen height + filename strip + control bar + gap`, scaled by zoom). The ◀ ▶ buttons wrap inside the screen's own row. Set with the Rows button in the floating bar or the Rows cell on the VR panel (cycles 1 → 2 → 3).
- **Eye height:** `eyeY` is the viewer's real head height, read from the headset about 20 frames after VR starts (`calibrateEye()`, also run by the Eye cell on the VR panel); before that, and in the flat view, it is 1.5 m (0 when there is no `local-floor`). The middle of each screen (not the strip and bar below it) sits at `eyeY`.
- VR panel (twelve cells of 120 px, canvas 1440 px, plane 1.4 m): Auto, CW/CCW, Speed −, Speed +, Zoom −, Zoom +, Vol −, Vol +, Shuffle, Rows, Eye, Exit. Control bar skip buttons are −10 % / +10 % of the video length.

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
