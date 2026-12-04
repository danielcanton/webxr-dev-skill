---
name: webxr-dev
description: WebXR/VR development guide for Three.js and React Three Fiber (@react-three/xr) on Meta Quest — session setup, camera rig, controllers, teleport, VR UI panels, passthrough, postprocessing limits, performance budget, on-device debugging, and pitfalls from shipping VR. Use when adding VR/AR to a Three.js or R3F app, or debugging WebXR rendering, input or performance.
---

# WebXR Development Guide

A practical guide for building WebXR (VR/AR) experiences with Three.js, based on hard-won lessons from shipping VR on Meta Quest headsets.

## When to Use This Skill

Invoke with `/webxr-dev` when:
- Adding VR/AR support to a Three.js application
- Debugging WebXR rendering issues
- Implementing VR interaction systems (panels, teleport, controllers, hands)
- Adding passthrough/AR to an existing VR application

---

## Critical Rule: immersive-vr vs immersive-ar

**This is the single most important decision in your WebXR app.**

### immersive-vr (Default — Use This)
- Framebuffer is **opaque**. The compositor displays your render as-is.
- `scene.background`, `setClearColor()` work normally.
- Three.js renders backgrounds, fog, skyboxes correctly.
- Standard VR behavior — everything just works.

### immersive-ar (Passthrough — Dragons Here)
- Framebuffer **alpha controls camera blending**: alpha=0 → full passthrough, alpha=1 → full render.
- Three.js **skips `scene.background` rendering** in AR sessions intentionally.
- `setClearColor(color, 1)` may be overridden by Three.js XR path.
- Every pixel in every scene must explicitly output alpha=1.0 to block the camera feed.
- Shaders with `gl_FragColor = vec4(color, 1.0)` are fine, but MeshBasicMaterial/MeshStandard may not be.
- **You cannot toggle between VR and AR mid-session** — the session mode is fixed at request time.

### The Rule
```
Start with immersive-vr. Only switch to immersive-ar when you have:
1. A specific passthrough use case
2. The ability to test on-device
3. A plan for managing alpha in every material and shader
```

**Never** default to `immersive-ar` just because the device supports it. A Quest 3 supports both — always prefer `immersive-vr` unless passthrough is the primary experience.

---

## Session Setup

### Requirements
- **Secure context:** WebXR only runs over HTTPS or on `localhost`. A LAN URL like `http://192.168.1.20:5173` will not offer VR.
- **User gesture:** `requestSession()` must be called from a click or tap handler. `VRButton` / `XRButton` from `three/addons/webxr/` do this for you.
- **Render loop:** use `renderer.setAnimationLoop(fn)`, never `requestAnimationFrame`. The XR session drives its own frame timing; a `requestAnimationFrame` loop stops rendering to the headset.

### Minimal Working Setup
```typescript
const xr = navigator.xr;
const supported = await xr.isSessionSupported("immersive-vr");
if (!supported) return;

const sessionInit: XRSessionInit = {
  optionalFeatures: [
    'local-floor',      // Floor-level reference space
    'bounded-floor',    // Room-scale boundary
    'hand-tracking',    // Quest hand tracking
    'layers',           // XRProjectionLayer + composition layers
  ],
};

const session = await xr.requestSession("immersive-vr", sessionInit);
renderer.xr.setReferenceSpaceType("local-floor");
renderer.xr.setSession(session);
renderer.setAnimationLoop(render);
```

### Valid Feature Descriptors
Common strings recognized in `optionalFeatures` / `requiredFeatures`:
`anchors`, `bounded-floor`, `depth-sensing`, `dom-overlay`, `hand-tracking`, `hit-test`, `layers`, `light-estimation`, `local`, `local-floor`, `mesh-detection`, `plane-detection`, `unbounded`, `viewer`.

Unknown optional features are ignored silently: no error, no effect. An unknown *required* feature makes `requestSession()` reject.

### Framebuffer Resolution and Foveation
Three.js creates the XR base layer itself inside `renderer.xr.setSession()`: an `XRProjectionLayer` when `layers` is supported, otherwise an `XRWebGLLayer`. **Do not create your own `XRWebGLLayer` and call `updateRenderState({ baseLayer })`** — `setSession()` replaces it.

Set resolution and foveation on the renderer **before** `setSession()`:
```typescript
// 1.0 = the device's recommended resolution (Three.js default)
renderer.xr.setFramebufferScaleFactor(1.0);   // raise toward native only if GPU allows
renderer.xr.setFoveation(1.0);                // 0 = none, 1 = max (Three.js default); lower it if edges look blurry
renderer.xr.setReferenceSpaceType("local-floor");
await renderer.xr.setSession(session);
```

- **Anti-aliasing:** the XR layer copies `antialias` from the WebGL context attributes. Create the renderer with `antialias: true` or VR has jagged edges. MSAA is cheap on Quest's tiled GPU.
- **Blurry image:** check foveation first, then scale factor. A scale factor above 1.0 costs GPU time fast.

### Adding Passthrough Later (If Needed)
Passthrough requires `immersive-ar`, not `immersive-vr`. There is no `'passthrough'` optional feature — that string is not part of the WebXR spec.

```typescript
// Request an AR session — the device composites your render over the camera feed
const session = await xr.requestSession("immersive-ar", {
  optionalFeatures: ['local-floor', 'hand-tracking', 'hit-test'],
});
// session.environmentBlendMode will be "alpha-blend" on Quest
```

In `immersive-ar`, framebuffer alpha controls camera blending: alpha=0 shows full passthrough, alpha=1 shows your render. You cannot switch between VR and AR mid-session — the mode is fixed at request time.

---

## Shader Considerations for VR

### Inverted Sphere Skybox Pattern
For custom shader skyboxes (ray marching, procedural stars, etc.), use a standard sphere with `DoubleSide`:
```typescript
const sphereGeo = new THREE.IcosahedronGeometry(50, 5);
// Do NOT call sphereGeo.scale(-1, 1, 1) — see "Geometry Inversion Trap" below
const material = new THREE.ShaderMaterial({
  vertexShader, fragmentShader,
  side: THREE.DoubleSide,  // Guarantees visibility from inside — no culling surprises
  depthWrite: false,
});
const vrSphere = new THREE.Mesh(sphereGeo, material);
vrSphere.frustumCulled = false;
```

#### Geometry Inversion Trap
**Never combine `sphereGeo.scale(-1, 1, 1)` with `side: THREE.BackSide`.**

- `scale(-1,1,1)` flips the winding order AND normals (normals now point inward)
- `BackSide` renders the face **opposite** to the normal direction
- With inward normals, `BackSide` renders the **outside** — camera inside sees nothing
- This is a double-negation that makes the sphere invisible

**Safe options for camera-inside-sphere rendering:**
1. **`DoubleSide` (recommended):** Renders both faces, eliminates all culling ambiguity. The shader determines what to draw via ray direction — double-rendering has zero visual cost.
2. **Standard geometry + `BackSide`:** Works in theory (outward normals, BackSide renders inner faces) but winding order can be ambiguous across geometry types.
3. **Inverted geometry + `FrontSide`:** Also works but equally fragile.

Use `DoubleSide` and stop worrying about it.

### VR Camera Position
In VR, the camera is at the user's physical head position (~1.6m above floor). This affects:
- **Ray marching shaders**: If the BH/object is at origin, camera may be inside or too close to it.
- **Fix**: Position objects relative to where the user will be looking (eye level, a few meters ahead).
- **Example**: For a black hole with rs=0.2, position at (0, 1.6, -5) — eye level, 5m ahead. At 25x the Schwarzschild radius, lensing is clearly visible without overwhelming the view.

#### Object Scale in VR
Objects that look fine on desktop often feel enormous in VR because you have real spatial perception. **Always reduce the effective size of objects for VR.** Example: a black hole with mass=1.5 (rs=1.5m) works on desktop but in VR it's a room-sized sphere. Reduce to mass=0.2 for a manageable, dramatic effect. Test iteratively — there's no substitute for in-headset scale perception.

### Stereo Parallax
The VR vertex shader must pass **per-eye camera position** for correct stereo:
```glsl
varying vec3 vCameraPos;
void main() {
  vCameraPos = cameraPosition; // Three.js sets this per-eye in VR
  // ...
}
```
Do NOT hardcode camera position — each eye renders from a different offset.

---

## Post-Processing in VR

### The `postprocessing` Library Does NOT Support WebXR
The `postprocessing` npm package (EffectComposer, BloomEffect, etc.) has **zero XR/stereo awareness**. It cannot render to the XR framebuffer.

In the render loop, VR mode must bypass the composer:
```typescript
if (renderer.xr.isPresenting) {
  renderer.render(scene, camera);  // Direct render — no composer
} else {
  composer.render(delta);           // Desktop gets postprocessing
}
```

**Consequence:** Effects done by the composer (bloom, distortion, chromatic aberration, a `ToneMappingEffect`) are invisible in VR. Three.js's own `EffectComposer` from `three/addons` has the same limit.

**Tone mapping and color space still work** if set on the renderer: `renderer.toneMapping` and `renderer.outputColorSpace` apply when rendering to the XR framebuffer. Move tone mapping out of the composer and onto the renderer so desktop and VR match.

### VR-Compatible Alternatives
Replace screen-space postprocessing with 3D scene objects:

| Desktop Effect | VR Replacement |
|----------------|----------------|
| Bloom | Emissive materials, MeshBasicMaterial with bright colors, additive blending |
| Screen distortion | Expanding shockwave ring meshes (RingGeometry + DoubleSide + fade) |
| Tone mapping | `renderer.toneMapping` (works in XR) |
| Color grading | Adjust material colors directly |
| Glow | Larger, brighter MeshBasicMaterial spheres with transparency |

**Example — merger collision effect:**
```typescript
// Glow sphere: scale up + color shift at peak
this.glowMaterial.opacity = glowIntensity * 0.9;
this.mergerGlow.scale.setScalar(1 + glowIntensity * 5);
// Purple → white shift
this.glowMaterial.color.setRGB(
  0.39 + glowIntensity * 0.61,
  0.40 + glowIntensity * 0.60,
  0.95 + glowIntensity * 0.05
);

// Expanding shockwave ring
const shockProgress = Math.max(0, (playbackTime - mergerNorm) * 6);
if (shockProgress > 0 && shockProgress < 1) {
  shockwaveMaterial.opacity = (1 - shockProgress) * 0.7;
  shockwaveRing.scale.setScalar(1 + shockProgress * 15);
} else {
  shockwaveMaterial.opacity = 0;
}
```

---

## Camera Rig Architecture

### The Rig Pattern
All movable objects (camera, controllers, teleport target) live under a single `cameraRig` group:
```
scene
  └── cameraRig (THREE.Group)
      ├── camera (PerspectiveCamera)
      ├── controller1
      ├── controller2
      └── teleportTarget
```

Moving the rig moves everything together. The XR system updates the camera's **local** transform from headset tracking; the rig provides the **world** offset.

### Critical: World-Space vs Local-Space Coordinates
**Any child of `cameraRig` receives positions in rig-local space.** When raycasting against world-space objects (ground plane, scene objects), you MUST convert the hit point before assigning to a rig child:

```typescript
// WRONG — world hit assigned as local position → offset by rig transform
teleportTarget.position.copy(worldHitPoint);

// CORRECT — convert to rig-local space first
teleportTarget.position.copy(worldHitPoint);
cameraRig.worldToLocal(teleportTarget.position);
```

This applies to:
- Teleport target ring/reticle
- Any preview markers or indicators that are children of the rig
- Anything positioned from a raycast result

Without `worldToLocal()`, the marker appears offset from the actual ray intersection — the offset grows as the rig moves further from origin.

---

## Locomotion

### Thumbstick Mapping (Quest Controllers)
```
Left controller:
  axes[2] = strafe (left/right)
  axes[3] = forward/back
  buttons[1] = grip (hold for fly mode)
  buttons[3] = thumbstick press (menu toggle)
  buttons[4] = X button

Right controller:
  axes[2] = horizontal turn (left/right)
  axes[3] = vertical fly (up/down)
  buttons[1] = grip
  buttons[3] = thumbstick press
```

### Ground-Locked vs Fly Mode
```typescript
if (leftGrip) {
  // Fly mode: full 3D movement following head direction
  // forward/right keep Y component from camera quaternion
} else {
  // Ground mode: project to XZ plane
  forward.y = 0; forward.normalize();
  right.y = 0; right.normalize();
}
```

### Right Stick: Horizontal Turn + Vertical Fly
```typescript
// Horizontal: rotate the rig (yaw)
if (Math.abs(rx) > DEAD_ZONE) {
  cameraRig.rotateY(-rx * TURN_SPEED * dt);
}
// Vertical: move up/down (NOT pitch rotation — see below)
if (Math.abs(ry) > DEAD_ZONE) {
  cameraRig.position.y += -ry * MOVE_SPEED * 0.5 * dt;
}
```

#### Why NOT Pitch Rotation on the Rig
**Do not use `cameraRig.rotateX()` for vertical look.** The XR headset controls camera orientation via head tracking. Rotating the rig on X conflicts with the headset's own pitch — the rotation is applied but immediately composed with the headset pose, creating disorienting or invisible results.

- **Yaw (rotateY) works** because it rotates the rig as a whole in world space — consistent with the user turning in place.
- **Pitch (rotateX) fails** because the headset already handles vertical look via physical head movement. Tilting the world against the inner ear is also a fast route to motion sickness.
- **Use vertical fly** (position.y) instead — the user moves up/down and uses their head to look around.

### Teleport
- Raycast from controller against ground plane
- On trigger release, move camera rig to hit point
- Always set `cameraRig.position.y = 0` for ground-level teleport
- **Remember:** teleport target is a rig child — use `worldToLocal()` on the hit point

### Movement Speed
Default 2 m/s feels sluggish in large scenes. **5 m/s** is a good baseline for exploration. Vertical fly at half speed (2.5 m/s) feels natural.

---

## VR UI Panels

### The Pattern
Use a textured plane mesh that floats in world space. Render UI to a canvas, apply as texture.

```typescript
class VRPanel {
  mesh: THREE.Mesh;      // Plane with CanvasTexture
  canvas: HTMLCanvasElement;
  ctx: CanvasRenderingContext2D;

  // Position in front of camera. The camera is a rig child, so its
  // .position/.quaternion are rig-local: use world-space values.
  positionInFront(camera: THREE.Camera, distance: number) {
    const camPos = camera.getWorldPosition(new THREE.Vector3());
    const camQuat = camera.getWorldQuaternion(new THREE.Quaternion());
    const forward = new THREE.Vector3(0, 0, -1).applyQuaternion(camQuat);
    forward.y = 0; forward.normalize();           // keep the panel upright
    this.mesh.position.copy(camPos).addScaledVector(forward, distance);
    this.mesh.lookAt(camPos);
  }
}
```

### Interaction
- Raycast from controller/hand against panel mesh
- Convert intersection UV to canvas coordinates
- Hit-test against button regions
- Visual feedback: reticle dot at intersection, ray color change, hover state

### Tips
- Start panel hidden, toggle with menu button (thumbstick press or X button)
- Keep buttons large (at least 0.15m tall) for easy targeting
- Use high contrast colors (panel renders at VR resolution)
- Render order matters — set `renderOrder` to ensure panel is always visible

---

## Testing & Debugging

### Emulators Cover Logic, Not Feel
Use an emulator for session start, input wiring and state logic without a headset:
- **Immersive Web Emulator** (Meta, Chrome extension) — fakes a Quest headset and controllers in desktop Chrome.
- **IWER** (`iwer` on npm) — the same emulation as a library; good for automated tests (Playwright).

An emulator tells you nothing about:
- Stereo rendering correctness
- Controller/hand interaction feel
- Performance at VR frame rates (72-120 fps)
- Alpha blending behavior in AR mode
- Spatial audio and haptics

### Remote Debugging Setup
1. Enable **Developer Mode** via the Meta phone app (Devices > Headset Settings > Developer Mode)
2. Connect Quest to PC via USB, approve connection dialog in headset
3. Open `chrome://inspect/#devices` in desktop Chrome
4. Your Quest browser tabs appear — click **inspect** for full DevTools
5. **Wireless option:** `adb tcpip 5555` then `adb connect <quest-ip>:5555`

### Local Dev Server on the Quest
WebXR needs a secure context, so `http://<lan-ip>:5173` will not start a session. Forward the port over adb and use localhost:
```bash
adb reverse tcp:5173 tcp:5173   # then open http://localhost:5173 in Quest Browser
```
The alternative is HTTPS on the dev server (e.g. `@vitejs/plugin-basic-ssl`) and accepting the certificate in the headset.

**Note:** The Developer menu location changes across Quest firmware versions. Try:
- Settings > System > Developer
- Settings > Developer
- Settings > Advanced > Developer

If no Developer option exists, you need to register at developer.meta.com first (free), enable via the phone app, and reboot the Quest.

### Quest Browser vs PWA
- **Always test in Quest Browser first** (not the PWA)
- PWAs cache aggressively — stale builds cause confusion
- Use incognito tab or hard-refresh to ensure latest code
- If the PWA is installed, it may run a completely different version

### Iteration Loop
1. Make change
2. Deploy, or use `adb reverse` + localhost
3. Hard-refresh in Quest Browser
4. Test specific feature
5. Check console via remote debugging

**Do not** iterate blindly without on-device testing. Four rounds of blind fixes cost more than setting up remote debugging once.

---

## Common Pitfalls

### 1. Requesting immersive-ar When You Mean immersive-vr
See the Critical Rule above. This single mistake cascades into dozens of rendering issues.

### 2. Objects at Origin with Camera at (0, 1.6, 0)
In VR, the camera is at head height. Objects at origin are at your feet. Position objects at eye level for the best experience.

### 3. scene.background Doesn't Work in AR
Three.js intentionally skips background rendering in AR sessions. You must fill the background yourself (opaque sky sphere, shader output with alpha=1).

### 4. Geometry Inversion + BackSide = Invisible
`scale(-1,1,1)` + `BackSide` double-negates face culling. Use `DoubleSide` instead. See "Geometry Inversion Trap" above.

### 5. Transparent Materials in VR
Materials with `transparent: true` render differently in AR vs VR. In VR, transparency is visual only. In AR, low alpha = passthrough camera.

### 6. Forgetting frustumCulled = false
Large skybox spheres may be culled by the VR camera's frustum. Always set `frustumCulled = false` on skybox meshes.

### 7. Not Disposing Geometries/Materials on Mode Switch
If you swap geometries (e.g., large sphere ↔ small sphere), always `.dispose()` the old one to prevent GPU memory leaks.

### 8. Hand-Made XRWebGLLayer Gets Replaced
`renderer.xr.setSession()` creates its own base layer. Set `renderer.xr.setFramebufferScaleFactor()` and `setFoveation()` before `setSession()`, and create the renderer with `antialias: true`.

### 9. Post-Processing Effects Invisible in VR
The `postprocessing` library doesn't support WebXR. Composer effects are skipped when `renderer.xr.isPresenting`. Use 3D scene objects instead, and set tone mapping on the renderer.

### 10. Teleport/Reticle Misaligned with Controller Ray
If the teleport target or reticle is a child of `cameraRig`, world-space hit points must be converted to local space via `cameraRig.worldToLocal()`. Otherwise the marker is offset by the rig's position.

### 11. Right Stick Pitch Rotation Doesn't Work
`cameraRig.rotateX()` conflicts with headset tracking. Use vertical position movement (fly up/down) instead. Only yaw (`rotateY`) works reliably on the rig.

### 12. Using requestAnimationFrame
The headset gets no frames. Use `renderer.setAnimationLoop()` (R3F does this for you).

### 13. Testing Over a Plain-HTTP LAN URL
WebXR needs HTTPS or localhost. Use `adb reverse` or an HTTPS dev server.

---

## React Three Fiber + @react-three/xr

This section covers the R3F ecosystem specifically. The patterns above apply to vanilla Three.js — this section covers the React layer on top.

### XR Store Setup
```typescript
import { createXRStore, XR, useXR } from "@react-three/xr";

const xrStore = createXRStore({
  hand: true,
  controller: { teleportPointer: true }, // teleport is OFF by default
  frameBufferScaling: 0.75, // Reduce VR render resolution if GPU-constrained
});
```

### Detecting VR vs Desktop
Use `useXR` to conditionally render VR-only components. **Never** render VR overlays, chase cameras, or fade effects on desktop — they will interfere with OrbitControls and cause visual bugs.

```typescript
function VRScene() {
  const xrMode = useXR((s) => s.mode);
  const isInVR = xrMode !== null; // null = desktop, "immersive-vr" = VR

  return (
    <>
      {/* Always render */}
      <CameraRig ref={cameraRigRef} />
      <Track />
      <Cars />

      {/* VR-only components */}
      {isInVR && (
        <>
          <FollowCamController />
          <VRFadeOverlay />
          <ComfortVignette />
          <VRViewModePanel />
        </>
      )}

      {/* Desktop-only */}
      {!isInVR && <OrbitControls />}
    </>
  );
}
```

### Controller Interaction — Use the Built-in System
@react-three/xr provides native controller ray rendering and pointer events. **Do NOT build custom ray rendering** by creating standalone `<Line>` objects — they won't be attached to the controller's 3D object and will sit at origin.

Instead, rely on the built-in pointer system:
- `controller: true` in the XR store enables controller models with rays
- Standard R3F `onClick`, `onPointerOver`, `onPointerOut` events work on meshes
- The XR system handles raycasting from controllers automatically

```typescript
// WRONG — custom ray rendering (broken, rays stuck at origin)
function ControllerRay({ controller }) {
  const rayRef = useRef();
  // This <group> is NOT attached to the controller object
  return <group><line ref={rayRef} /></group>;
}

// CORRECT — use built-in pointer events on meshes
<mesh onClick={(e) => { e.stopPropagation(); selectCar(driverNumber); }}>
  <boxGeometry args={[0.01, 0.01, 0.01]} />
  <meshBasicMaterial transparent opacity={0} depthWrite={false} />
</mesh>
```

### Invisible Hitboxes
Neither Three.js's `Raycaster` nor the @react-three/xr pointer system checks `visible` — a `visible={false}` mesh still receives pointer events. That makes it a good invisible hitbox. To stop a mesh from being hit, use `raycast={() => null}` or the `pointerEvents="none"` prop, not `visible`.

```typescript
// Clickable, not rendered
<mesh visible={false} onClick={handleClick}>
  <boxGeometry />
</mesh>

// Rendered, not clickable (e.g. a decal over a button)
<mesh pointerEvents="none">...</mesh>
```

### React Reconciliation is Expensive in VR
React state updates trigger component re-renders. In VR at 72-90fps, frequent React re-renders are devastating to performance. The React reconciliation cycle (diffing virtual DOM, updating Three.js scene graph) runs on the main thread and competes with the XR frame loop.

**Pattern: Throttle React state updates, use `useFrame` for smooth motion.**

```typescript
// In the parent page (outside Three.js):
// Throttle state updates to ~15fps instead of every requestAnimationFrame
const RENDER_INTERVAL = 66; // ms
if (time - lastRenderTime >= RENDER_INTERVAL) {
  lastRenderTime = time;
  setPositions(interpolateAll(buffers, currentTime)); // Triggers React re-render
}

// In the Three.js component (inside Canvas):
// useFrame runs at full VR frame rate WITHOUT React re-renders
function Car({ targetPosition }) {
  const ref = useRef();
  useFrame(() => {
    ref.current.position.lerp(targetPosition, 0.3); // Smooth at 72fps+
  });
  return <group ref={ref}>...</group>;
}
```

**Rule of thumb:** Props update at 10-15fps via React. Visual smoothness comes from `useFrame` lerping between prop updates at full frame rate.

### XROrigin and Locomotion
@react-three/xr provides `XROrigin` (the camera rig) and `useXRControllerLocomotion`:

```typescript
import { XROrigin, useXRControllerLocomotion } from "@react-three/xr";

function CameraRig({ ref }) {
  const internalRef = useRef();
  useImperativeHandle(ref, () => internalRef.current);

  useXRControllerLocomotion(
    internalRef,
    { speed: 5 },                              // Movement
    { type: "snap", degrees: 45, deadZone: 0.5 }, // Rotation
    "left",                                     // Which hand for movement
  );

  return <XROrigin ref={internalRef} position={[0, 0, 0]} />;
}
```

To disable locomotion conditionally (e.g., in chase camera mode), set speed to 0:
```typescript
const speed = vrViewMode === "tabletop" ? 5 : 0;
```

### Teleport System
@react-three/xr provides `TeleportTarget`. **It does nothing unless the teleport pointer is enabled** in the store: `controller: { teleportPointer: true }` (default `false`).
```typescript
import { TeleportTarget } from "@react-three/xr";

<TeleportTarget onTeleport={(point) => {
  originRef.current.position.set(point.x, 0, point.z);
}}>
  <mesh rotation={[-Math.PI / 2, 0, 0]}>
    <planeGeometry args={[100, 100]} />
    <meshBasicMaterial visible={false} />
  </mesh>
</TeleportTarget>
```

---

## VR Performance Budget (Quest 3)

### WebGL Context Loss
If the GPU runs out of resources, the WebGL context is lost — the screen goes black and the XR session breaks. This is the #1 VR failure mode. Prevention:

#### Canvas Configuration
```typescript
<Canvas
  dpr={1}  // Force device pixel ratio to 1 (no supersampling)
  gl={{
    antialias: true,            // XR layer copies this; false = jagged edges in VR
    powerPreference: "high-performance",
  }}
>
```

#### XR Store Configuration
```typescript
const xrStore = createXRStore({
  frameBufferScaling: 0.75, // Render at 75% VR resolution if needed
  foveation: 1,             // Max fixed foveation: cheapest edges
});
```
Reach for resolution and foveation before turning off anti-aliasing.

### Material Budget
**MeshStandardMaterial is expensive.** It runs per-pixel lighting with PBR shading — multiple texture lookups, normal mapping, roughness/metalness calculations, per light. In VR (2x render for stereo), this cost doubles.

| Material | Cost | When to Use |
|----------|------|-------------|
| MeshBasicMaterial | 1x | Default for VR — flat color, no lighting calc |
| MeshStandardMaterial | 5-10x | Desktop only, or sparingly on hero objects |
| ShaderMaterial | varies | Custom shaders — profile carefully |

**Rule:** Use `MeshBasicMaterial` everywhere in VR unless you have specific lighting needs. Remove directional/point lights when using only basic materials (they add GPU cost even if unused by basic materials, because other standard materials in the scene still process them).

### Draw Call Budget
A conservative budget for Quest 3 Browser is ~100-150 draw calls at 72fps (our measurement; profile your own scene). Each unique material + geometry combination = 1 draw call. In VR, each draw call renders twice (once per eye).

| Scene Element | Draw Calls | Notes |
|--------------|-----------|-------|
| 20 cars (individual GLB clones) | 20-40 | Each clone = separate draw call |
| Track (4 extruded geometries) | 4 | Track, kerbs L/R, runoff |
| DRS zones | 2-3 | One per zone |
| Canvas-texture VR panels | 5-6 | Telemetry, classification, minimap, etc. |
| Lights | 0 | But they add fragment shader cost |
| **Total** | **~35-55** | Safe for Quest 3 |

If you exceed ~100 draw calls, consider:
- **InstancedMesh** for repeated objects (e.g., 20 identical car models)
- Merging geometries with `BufferGeometryUtils.mergeGeometries()` (renamed from `mergeBufferGeometries` in r151)
- Reducing VR panel count (show one at a time)

### Geometry Budget
- Track extrusion: **500 steps max** (1000 is overkill and doubles vertex count)
- Remove wireframe overlays (doubles draw calls for zero VR benefit)
- Remove normal maps, roughness maps when using MeshBasicMaterial

### Texture Budget
- Canvas textures for VR panels: **320x200 or smaller** — they don't need to be high-res
- Throttle canvas redraws to 5Hz (every 200ms), not every frame
- Dispose textures when panels are hidden

---

## Architecture Recommendations

### Session Mode as App-Level Decision
Don't let individual scenes choose session mode. The XR manager should request the session, and scenes should adapt to what they get.

```typescript
// Good: XR manager decides
const mode = "immersive-vr"; // App-level decision

// Bad: Scene tries to change session type
if (userWantsPassthrough) requestSession("immersive-ar"); // Can't switch mid-session
```

### Scene Interface for VR
```typescript
interface Scene {
  supportsXR?: boolean;
  init(ctx: SceneContext): Promise<void>;
  update(dt: number, elapsed: number): void;
  dispose(): void;
}
```

Scenes should:
- Detect `renderer.xr.isPresenting` in update loop
- Switch between desktop and VR rendering modes
- Register/unregister VR panels with the XR manager
- Clean up VR state in dispose

### Passthrough as a Future Feature
If you need passthrough later, implement it as:
1. A separate "Enter AR" button (distinct from "Enter VR")
2. Using `immersive-vr` + `passthrough` optional feature + XR composition layers
3. OR using `immersive-ar` with a complete alpha management strategy tested on-device

Never bolt passthrough onto a working VR app without dedicated testing.
