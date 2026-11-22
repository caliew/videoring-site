# WebXR App Framework (from "Video Ring")

Context to paste into a new chat when building a **new WebXR application** that must run well in **Enter VR** mode on a PICO 4 (Wolvic or PICO browser), reusing the framework proven in the Video Ring project.

## How to use this file

1. Start a new chat and paste everything under **Instructions for Claude** below.
2. Attach `index.html` from Video Ring as the reference implementation (and `README.md` if you want the full history).
3. Then paste your **new app brief** (fill in the template at the end), and ask Claude to confirm its understanding and ask clarifying questions before writing code.

---

## Instructions for Claude

I want to build a new application as a **single-file WebXR page** (`index.html`) that runs in the PICO 4 browser (Wolvic or PICO browser), with a flat preview in a normal browser and a real immersive mode when the user presses **Enter VR**. Reuse the architecture, constants and lessons below, which come from my working Video Ring project (attached). Ask me clarifying questions about the new app first, then build it.

Working style: when I ask for a small change, give me a snippet to paste (or a precise edit) rather than regenerating the whole file; give the full file when I ask for it. Always include a version stamp (`const VERSION = 'YYYY-MM-DD · build N'`) shown in the page, and bump it on every change so I can confirm my deploy updated.

### Fixed constraints

- One `index.html`: HTML, CSS and JS inline. three.js **r128** from `https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js`. No build step. Only scripts from cdnjs / jsDelivr may be added if truly needed.
- Hosted over **HTTPS** (Cloudflare static hosting). WebXR does not work on plain `http://` (only `localhost`, which I use over USB with `adb reverse`).
- Browser pickers: **a file picker or text input cannot be used inside VR**. Anything the user must type or choose has to be done before entering VR, or built as VR-native UI drawn in the scene.
- Typographic punctuation in all visible text (’ “ ” −), and no emoji on canvas textures (fonts may be missing in the headset).

### Architecture to reuse

**Scene setup**

```js
const scene = new THREE.Scene();
const camera = new THREE.PerspectiveCamera(70, innerWidth / innerHeight, 0.1, 50);
camera.position.set(0, EYE, 0); camera.rotation.order = 'YXZ';       // EYE = 1.5 m
const renderer = new THREE.WebGLRenderer({ antialias: true });
renderer.setPixelRatio(Math.min(devicePixelRatio, 2));
renderer.setSize(innerWidth, innerHeight);
renderer.xr.enabled = true;
renderer.xr.setReferenceSpaceType('local-floor');
document.body.prepend(renderer.domElement);
const ring = new THREE.Group(); scene.add(ring);   // content that the thumbstick can turn or move
```

**Own VR flag.** Keep `let inXR = false;` set true after `renderer.xr.setSession(s)` and false at the start of the session `end` handler. Use `inXR` for all of your own logic instead of `renderer.xr.isPresenting`.

**Entering VR (with fallback)**

```js
async function enterVR() {
  if (!navigator.xr) { msg(window.isSecureContext ? 'No WebXR in this browser.' : 'VR needs https://.'); return; }
  try {
    let s;
    try { s = await navigator.xr.requestSession('immersive-vr', { optionalFeatures: ['local-floor'] }); }
    catch (e1) { s = await navigator.xr.requestSession('immersive-vr'); }   // retry with no extras
    const floor = s.enabledFeatures ? s.enabledFeatures.includes('local-floor') : true;
    renderer.xr.setReferenceSpaceType(floor ? 'local-floor' : 'local');
    eyeY = floor ? EYE : 0; layoutAll();          // without a floor, origin is at head height
    s.addEventListener('end', onVRExit);
    await renderer.xr.setSession(s);
    inXR = true;
    hideDomUi();
  } catch (e) { msg('Couldn’t start VR: ' + e.message); }
}
```

**Leaving VR (this exact sequence fixed a frozen flat view)**

```js
function onVRExit() {
  inXR = false; eyeY = EYE; layoutAll(); showDomUi();
  camera.position.set(0, EYE, 0); camera.quaternion.identity(); camera.scale.set(1, 1, 1);
  camera.fov = 70; camera.aspect = innerWidth / innerHeight; camera.updateProjectionMatrix();
  setTimeout(() => {
    if (renderer.xr.isPresenting) renderer.xr.isPresenting = false;   // three.js flag can stay stuck
    try {
      const gl = renderer.getContext();
      if (renderer.setFramebuffer) renderer.setFramebuffer(null);
      renderer.setRenderTarget(null);
      gl.bindFramebuffer(gl.FRAMEBUFFER, null);
      if (renderer.state && renderer.state.reset) renderer.state.reset();
    } catch (e) { lastErr = 'reset: ' + e.message; }
    renderer.setPixelRatio(Math.min(devicePixelRatio, 2)); renderer.setSize(innerWidth, innerHeight);
    renderer.setAnimationLoop(null); renderer.setAnimationLoop(frame);
  }, 150);
}
```

**Frame loop that cannot die, plus a watchdog**

```js
let frames = 0, lastErr = '';
function frame() {
  frames++;
  try { frameBody(); }
  catch (e) { console.error(e); lastErr = e.message; try { renderer.render(scene, camera); } catch (e2) {} }
}
renderer.setAnimationLoop(frame);
let lastFrames = -1;
setInterval(() => {                       // restart the loop if the flat view stops drawing
  const stalled = frames === lastFrames && !inXR;
  if (stalled) { renderer.setAnimationLoop(null); renderer.setAnimationLoop(frame); }
  lastFrames = frames;
  dbg.textContent = 'Frames: ' + frames + (stalled ? ' (restarted)' : '') + (lastErr ? '\nError: ' + lastErr : '');
}, 500);
```

**Controllers: green ray + trigger picking**

```js
const ray = new THREE.Raycaster(), rot = new THREE.Matrix4();
for (let i = 0; i < 2; i++) {
  const c = renderer.xr.getController(i);
  c.visible = false;
  c.add(new THREE.Line(new THREE.BufferGeometry().setFromPoints([new THREE.Vector3(), new THREE.Vector3(0, 0, -4)]),
                       new THREE.LineBasicMaterial({ color: 0x3ec6a8 })));
  c.addEventListener('connected', () => c.visible = true);
  c.addEventListener('disconnected', () => c.visible = false);
  c.addEventListener('select', () => {
    rot.identity().extractRotation(c.matrixWorld);
    ray.ray.origin.setFromMatrixPosition(c.matrixWorld);
    ray.ray.direction.set(0, 0, -1).applyMatrix4(rot);
    pick();
  });
  scene.add(c);
}
```

`pick()` raycasts against a list of interactive meshes (filter hidden ones yourself, because the raycaster ignores `visible`) and calls a per-object handler with the hit's `uv`. For flat mode use `ray.setFromCamera(ndc, camera)` on a click that was not a drag.

**Thumbstick and buttons (only while `inXR`; never touch `session.inputSources` after the session ended)**

```js
const session = renderer.xr.getSession();
if (session && inXR) {
  for (const src of Array.from(session.inputSources || [])) {
    const gp = src.gamepad; if (!gp) continue;
    const ax = gp.axes;
    const x = Math.abs(ax[2] || 0) > Math.abs(ax[0] || 0) ? (ax[2] || 0) : (ax[0] || 0);
    const y = Math.abs(ax[3] || 0) > Math.abs(ax[1] || 0) ? (ax[3] || 0) : (ax[1] || 0);
    // buttons (standard mapping, verify on the headset): [0] trigger, [1] grip, [3] stick press, [4] A/X, [5] B/Y
  }
}
```

Use edge detection (remember the previous state) for button presses. Used mapping in Video Ring: stick X turns the ring, stick Y moves it up or down, grip + stick Y zooms, A/X toggles a feature, B/Y exits VR.

**Canvas-drawn UI widgets (the way to build any VR-native UI)**

Draw buttons and text on a `CanvasTexture` applied to a `PlaneGeometry`, hit-test with the raycast hit's `uv`, redraw only when state changes (or about every 250 ms for live values).

```js
function canvasPanel(wM, hM, wPx, hPx, draw) {
  const cv = document.createElement('canvas'); cv.width = wPx; cv.height = hPx;
  const ctx = cv.getContext('2d');
  const tex = new THREE.CanvasTexture(cv); tex.minFilter = THREE.LinearFilter; tex.generateMipmaps = false;
  const mesh = new THREE.Mesh(new THREE.PlaneGeometry(wM, hM), new THREE.MeshBasicMaterial({ map: tex }));
  mesh.userData.redraw = () => { draw(ctx, wPx, hPx); tex.needsUpdate = true; };
  mesh.userData.redraw();
  return mesh;
}
// hit-test: column = Math.floor(hit.uv.x * cells); row = hit.uv.y > 0.5 ? 0 : 1   (uv.y is 0 at the bottom)
```

Sizing that worked on the PICO 4: a one-row panel 1.0 × 0.125 m at about 1 m distance, tilted toward the eyes (`position (0, eyeY − 0.8, −1)`, `rotation.x = −0.6`), cells of 128 × 128 px with bold 24 px text. Panels at about 3 m need larger text (the filename strips use 38 px on a 1024 × 64 canvas).

**Curved surfaces and placement around the viewer**

Bend a segmented plane onto a cylinder around the viewer: `x' = R·sin(x/R)`, `z' = R − R·cos(x/R)`. Place item `i` of a ring at angle `a`, position `(sin a · R, eyeY, −cos a · R)`, `rotation.y = −a` (faces the centre; do not use `lookAt` for children of a group that may be rotated). Item 0 is straight ahead and the next ones go to the right. For a closed ring of `n` slots, choose `R = itemWidth / (2π/n − 0.026)`.

**Page UI outside VR**

- Left side menu panel (width `min(380px, 100%)`, dark theme: bg `#10151c`, panel `#1a222d`, accent `#3ec6a8`) with inputs, a **Hide menu** button and a **Menu** button to bring it back.
- Floating bar at the bottom centre with **Enter VR** and the app's main controls.
- Status lines: page address, Secure context, WebXR, Immersive VR (`navigator.xr.isSessionSupported('immersive-vr')`), plus the debug line above (Frames, VR flags, last error).
- Flat preview: drag to look around, click to use controls (ignore drags), mouse wheel changes the field of view between 30° and 110°.
- Because the DOM is not visible in VR, every control that matters in VR needs a VR-native version (panel, bar or buttons in the scene) and a way to exit (red Exit button and B/Y).

### Lessons learned (do not repeat these mistakes)

1. **Frozen flat view after leaving VR:** reading `session.inputSources` on the ended session threw "not iterable" on every frame, before anything was drawn. Only read controllers while `inXR`, and keep the try/catch plus the render fallback.
2. **Plain `http://`** pages report Secure context: NO and cannot enter VR; the page then shows only the flat view.
3. **`requestSession` can reject** when `local-floor` is requested as a required feature; request it as optional and retry with no options.
4. **Wolvic's own upload dialog** only lists files Wolvic downloaded; large local files may not appear. Try the PICO browser, or stream from HTTPS addresses (CORS needed or textures stay black).
5. **No file pickers or keyboards inside VR.** Collect input before entering VR or draw an on-canvas keyboard.
6. **Browsers cache pages hard.** Show a version stamp and reload twice after deploying.
7. **Hidden meshes still get hit by the raycaster.** Filter the list of targets yourself.
8. **Do not redraw canvas textures every frame;** redraw on change or about every 250 ms.
9. **Do not use `renderer.xr.isPresenting`** for your own logic; use the own `inXR` flag.
10. **Performance:** keep draw calls and texture sizes modest, avoid heavy shaders, and test on the real headset (target 72 fps).

### Data and networking notes (for apps that load live data)

- Use `fetch` and `wss://` only to HTTPS/WSS endpoints (an HTTPS page cannot call plain `http://` APIs). The API must send CORS headers, or the data must come through a proxy of mine.
- API keys placed in a client-side page are visible to anyone who opens it; keep secrets on a server and expose only a limited endpoint.
- Charts and text in VR are drawn on canvas textures (use a canvas chart renderer, then upload it as a texture) or built from three.js geometry.

---

## New app brief (fill in, then paste after the instructions)

**App name and one-sentence goal:**

**What the user does in VR (interactions):** (look around only / point and click / thumbstick / grab and move / type)

**Content and data:** (where it comes from, format, size, update frequency, whether it needs an API, CORS or an auth key)

**Layout in space:** (ring around the viewer / one big curved wall / floating panels / 3D objects / seated or walking)

**What must work in the flat browser view too:**

**Controls I need in VR:** (buttons, panels, shortcuts)

**Performance concerns:** (number of items, video, big images, live updates)

**Hosting:** (Cloudflare static / VPS with HTTPS / need a small backend)

**Must-haves for the first build:**

**Nice-to-haves later:**
