# WebGPU Underwater Rendering & Cross-Platform UX Spec
## The Abyssal Kingdom — Submerged Swarna-Dwaraka (Rebuild)

**Owner:** Agent 4 (WebGPU + UX)
**Status:** Phase 1 spec — implementation-grade. Main agent implements directly from this document.
**Companion docs:** `00-project-brief.md` (frame, districts, control grammar), `01-code-audit.md`, `02-dwaraka-worldbuilding.md`, `03-procedural-architecture-spec.md`.

---

## 0. Conventions

- Units: metres, Y up, +X east, +Z south, -Z north. Water surface `y = +4`. Swim band `y = -4 .. -70`. Floor `y = -38 .. -95`.
- All shader code is WGSL in template strings or `<script type="text/wgsl">`. No build step, no CDN, no Three.js/Babylon.
- "WebGPU primary, WebGL2 fallback" — never a blank screen, never placeholder boxes.
- Native WebGPU entry: `navigator.gpu` → async adapter/device → `canvas.getContext('webgpu')` → `context.configure`.
- All numbers below are the *defaults*; presets in §6 override.

---

## PART A — WEBGPU PIPELINE

### 1. Boot & capability negotiation

#### 1.1 Why the current WebGL-only build fails

The source (`the_abyssal_kingdom_explore_submerged_swarna_dwaraka.html`) calls `canvas.getContext('webgl2') || canvas.getContext('webgl')` synchronously inside an IIFE, with no `navigator.gpu` path, no capability probe, no context-loss handling, and no adapter fallback. "Clean init" means: **feature-detect first, request resources asynchronously, configure only after device creation, and never touch the canvas context before negotiating**. Concretely:

1. Never create a context before probing `navigator.gpu`.
2. All context creation is async (`requestAdapter`, `requestDevice`).
3. Canvas sizing happens *before* `configure`, using `devicePixelRatio` capped.
4. `context.configure` is called once per (device, format) and re-called on resize only if format changes.
5. `uncapturederror` + `device.lost` are wired before any pipeline creation.
6. No synchronous GL calls; no `getContext('webgl2')` first.

#### 1.2 Feature-detection flow (pseudocode)

```js
async function boot() {
  showBootPanel({ state: 'probing' });
  const canvas = document.getElementById('webgpuCanvas');

  // 1. WebGPU?
  if (!('gpu' in navigator)) { return startWebGL2Fallback('no-navigator-gpu'); }

  // 2. Adapter
  let adapter = null;
  try {
    adapter = await navigator.gpu.requestAdapter({
      powerPreference: 'high-performance',   // 'low-power' on battery/mobile
      forceFallbackAdapter: false,
    });
  } catch (e) { adapter = null; }
  if (!adapter) {
    // retry low-power
    adapter = await navigator.gpu.requestAdapter({ powerPreference: 'low-power' });
  }
  if (!adapter) { return startWebGL2Fallback('no-adapter'); }

  // 3. Limits / features
  const adapterInfo = await adapter.requestAdapterInfo?.() ?? {};
  const requiredFeatures = [];
  if (adapter.features.has('timestamp-query')) requiredFeatures.push('timestamp-query');
  // optional: 'depth-clip-control', 'indirect-first-instance'
  const requiredLimits = {
    maxTextureDimension2D: 2048,
    maxStorageBufferBindingSize: 1 << 24,
    maxBufferSize: 1 << 26,
  };

  // 4. Device
  let device;
  try {
    device = await adapter.requestDevice({
      requiredFeatures,
      requiredLimits,
    });
  } catch (e) { return startWebGL2Fallback('device-request-failed', e); }

  // 5. Uncaptured errors + loss
  device.addEventListener('uncapturederror', (ev) => {
    console.error('WebGPU uncaptured:', ev.error);
    showCapabilityError(ev.error?.message ?? 'unknown');
  });
  (async () => {
    const info = await device.lost;
    console.warn('device lost:', info.reason, info.message);
    showDeviceLostScreen(info.reason);
    // attempt restore after 1.5s
    setTimeout(() => boot(), 1500);
  })();

  // 6. Canvas sizing + context
  const context = canvas.getContext('webgpu');
  if (!context) { return startWebGL2Fallback('no-webgpu-context'); }

  const format = navigator.gpu.getPreferredCanvasFormat(); // 'bgra8unorm' on most
  const dprCap = isMobile() ? 1.25 : 1.5;
  function sizeCanvas() {
    const dpr = Math.min(window.devicePixelRatio || 1, dprCap);
    const w = Math.max(1, Math.floor(canvas.clientWidth * dpr));
    const h = Math.max(1, Math.floor(canvas.clientHeight * dpr));
    if (canvas.width !== w || canvas.height !== h) {
      canvas.width = w; canvas.height = h;
      context.configure({ device, format, alphaMode: 'opaque',
        usage: GPUTextureUsage.RENDER_ATTACHMENT | GPUTextureUsage.COPY_SRC });
      renderer.onResize(w, h, dpr);
    }
  }
  sizeCanvas();
  new ResizeObserver(sizeCanvas).observe(canvas);

  // 7. Build pipelines (async, with error scopes)
  await buildPipelines(device, format);   // see §2, §3
  showBootPanel({ state: 'ready' });
  startRenderLoop(device, context, format);
}
```

#### 1.3 Boot / capability panel

A DOM overlay (`#bootPanel`) with stages: `probing → adapter → device → pipelines → ready`. Shows adapter vendor/architecture, limits (maxTextureDimension2D, maxStorageBufferBindingSize), chosen quality preset, DPR, MSAA, fallback reason. On failure: a polished compatibility screen (§1.4) with "Try WebGL2 mode" button.

Error scopes around pipeline creation:

```js
device.pushErrorScope('validation');
const pipe = device.createRenderPipeline({...});
const err = await device.popErrorScope();
if (err) { console.error('pipeline validation:', err.message); /* fallback */ }
```

#### 1.4 WebGL2 fallback scope

- Triggered when `navigator.gpu` missing, adapter/device request fails, or context creation fails.
- Renders the **same procedural meshes** (shared JS geometry buffers) with a simplified lit/caustic shader: Lambert+blinn, single directional light, cheap 2-octave caustic (sin-based), exponential fog, no MSAA beyond device, no bloom (or a single 3-tap blur). No boxes: same mesh data, simpler shading.
- Feature-detection flow: probe `navigator.gpu` first; on any failure path call `startWebGL2Fallback(reason)` which removes the WebGPU canvas (or reuses it as `webgl2`), creates a `webgl2` context, and runs the reduced renderer. Show a small badge "Compatibility mode (WebGL2)".
- Scope limits: no god-rays, no bloom chain, no timestamp queries, max 4 point lights, shadow map 512 (or none on low), particle count ÷3, DPR cap 1.0 on mobile.

#### 1.5 Tab visibility / context restore

- `document.addEventListener('visibilitychange', () => { if (document.hidden) pauseLoop(); else resumeLoop(); })`.
- On `device.lost`: show "Rendering paused — restoring…" overlay, attempt `boot()` again; if restore fails twice, switch to WebGL2 fallback.
- On window resize: re-size canvas; re-run `context.configure` only if dimensions changed; rebuild size-dependent targets (depth, HDR, bloom mip chain) lazily.

#### 1.6 Timestamp queries (optional)

If `timestamp-query` feature present, create `GPUQuerySet({ type:'timestamp', count: 4 })`, resolve into a 32-byte buffer, read back async (one frame late) to populate the perf chip. Never block the frame on readback.

---

### 2. Render graph

Per-frame pass order (desktop High preset). Mobile skips MSAA and reduces passes.

```
1. Shadow depth pass (optional, one cascade)        -> shadowMap (depth32float, 1024²)
2. Main HDR scene pass (MSAA 4x)                    -> colorMSAA (rgba16float, 4x), depthMSAA (depth32float, 4x)
   - sky dome, architecture, terrain, props, instanced kelp (opaque)
   - depth prepass optional: if used, main pass LOAD depth, no early-z recompute
3. Transparent pass (MSAA 4x, LOAD color/depth)     -> glass, water veil, particles, fish (alpha blend)
4. God-rays mask + radial blur (post, 1/2 res)      -> godRayTex (rgba8 or r11g11b10)
5. Caustics are IN-FORWARD (computed in fragment, projected) — no separate pass
6. Turbidity fog: in-forward (preferred) OR as a fullscreen post (depth-aware). Pick in-forward for MSAA coherence.
7. Bloom: threshold extract (1/2) -> downsample mip chain (1/2,1/4,1/8,1/16) -> blur -> upsample
8. Composite/tonemap pass (fullscreen triangle)     -> swapchain (bgra8unorm, sRGB)
   - tonemap (ACES), gamma, vignette, chromatic aberration, grain, underwater wobble (UV)
   - bloom composite, god-ray composite
9. UI pass (DOM overlay, separate; or 2D canvas for sonar) — not WebGPU
```

#### 2.1 Attachment formats

| Target | Format | Samples | Load/Store | Notes |
|---|---|---|---|---|
| swapchain | `bgra8unorm` (preferred) | 1 | clear/store | sRGB output via format |
| colorMSAA | `rgba16float` | 4 / 2 / 1 | clear/store | HDR |
| depthMSAA | `depth32float` | 4 / 2 / 1 | clear/store (depth) | reverse-Z optional; use standard 0..1 |
| shadowMap | `depth32float` | 1 | clear/store | 1024/512 |
| godRayTex | `rgba8unorm` or `r11g11b10ufloat` | 1 | clear/store | 1/2 res |
| bloom mip 0..N | `rgba16float` | 1 | clear/store | 1/2 → 1/16 |
| (optional) velocity | `rg16float` | 1 | — | for TAA (v2) |

#### 2.2 Load/store ops

- Main color: `loadOp: 'clear'` (sky clear value `rgba(0.02,0.07,0.12,1)`), `storeOp: 'store'` for MSAA resolve.
- Depth: clear `1.0`, store.
- Transparent pass: `loadOp: 'load'` on both color and depth (depth test, no depth write for particles; depth write for glass).
- Bloom extract: clear `0`.
- Composite: fullscreen triangle, no depth.

#### 2.3 Resize rules

- Recreate `colorMSAA`, `depthMSAA`, `shadowMap`? Shadow map size fixed by preset (not window). Recreate color/depth/bloom mip chain on canvas size change. Re-run `context.configure` only if format changes (it doesn't). Rebuild bind groups that reference resized textures.

---

### 3. Resource & bind group layout

Bind groups:
- **BG0 Frame** (vertex+fragment, per frame) — FrameUniforms + lights + caustics params.
- **BG1 Material** (fragment) — material params UBO + textures (normal, caustic LUT optional).
- **BG2 Object** (vertex) — per-draw model/normal matrix; dynamic offset for instancing.
- **BG3 Shadow** (fragment) — shadow map + sampler.

#### 3.1 FrameUniforms (std140-aligned, 256 bytes)

WGSL:

```wgsl
struct FrameUniforms {
  view: mat4x4<f32>,          // 0   (64)
  proj: mat4x4<f32>,          // 64  (64)
  viewProj: mat4x4<f32>,      // 128 (64)
  invViewProj: mat4x4<f32>,   // 192 (64)
  cameraPos: vec3<f32>,       // 256 (12) + pad4 -> 272
  time: f32,                  // 272
  waterLevel: f32,            // 276
  fogDensity: f32,            // 280
  fogAnisotropy: f32,         // 284
  sunDir: vec3<f32>,          // 288 (12) + pad4 -> 304
  sunColor: vec3<f32>,        // 304 (12) + pad4 -> 320
  ambientColor: vec3<f32>,    // 320 (12) + pad4 -> 336
  screenSize: vec2<f32>,      // 336 (8) + pad8 -> 352
  causticScale: f32,          // 352
  causticSpeed: f32,          // 356
  causticIntensity: f32,      // 360
  bloomThreshold: f32,        // 364
  exposure: f32,              // 368
  // pad to 384
};
```

Wait — WebGPU uniform buffers require 16-byte alignment for the *buffer* size and each member follows WGSL alignment. `mat4x4` = 16 alignment; `vec3` = 16 alignment in WGSL (std140-like for uniforms). Let me give a verified, conservative layout. Simpler: keep all vec3 as vec4 (pad explicitly) to avoid alignment surprises, and round buffer size to 256/512.

Revised FrameUniforms (all vec3 padded to vec4, total 512 bytes — safe):

```wgsl
struct FrameUniforms {
  view: mat4x4<f32>,        // offset 0
  proj: mat4x4<f32>,        // 64
  viewProj: mat4x4<f32>,    // 128
  invViewProj: mat4x4<f32>, // 192
  cameraPos: vec4<f32>,     // 256  (xyz + w=1)
  sunDir: vec4<f32>,        // 272  (xyz + w=0)
  sunColor: vec4<f32>,      // 288
  ambientColor: vec4<f32>,  // 304
  // scalars packed into a vec4
  time_waterLevel_fogDensity_fogAnisotropy: vec4<f32>, // 320
  screenSize_causticScale_causticSpeed_causticIntensity: vec4<f32>, // 336
  bloomThreshold_exposure_pad_pad: vec4<f32>, // 352
  // 368..512 reserved (144 bytes) for future / light count
};
```

Buffer size: **512 bytes** (multiple of 256, required for dynamic offsets; also safe for minUniformBufferOffsetAlignment).

#### 3.2 PerObject (model + normal matrix + material id)

```wgsl
struct ObjectUniforms {
  model: mat4x4<f32>,        // 0
  normalMatrix: mat4x4<f32>, // 64   (or mat3 padded to 4 rows)
  materialId: u32,           // 128
  flags: u32,                // 132
  _pad: vec2<u32>,           // 136
};
// size 144 -> pad to 256 for dynamic offset safety
```

Use dynamic offsets into a single `objectUBO` (size = numObjects × 256). Bind group 2 with `hasDynamicOffset: true`.

#### 3.3 Instance data (storage buffer, not uniform)

```wgsl
struct Instance {
  pos: vec3<f32>, scale: f32,   // 16
  rot: vec4<f32>,               // 16 (quat)
  color: vec4<f32>,             // 16
  seed: f32,                    // 4
  _pad: vec3<f32>,              // 12
};
// stride 64 bytes, std430 (storage buffer)
```

#### 3.4 Light array (storage buffer)

```wgsl
struct PointLight {
  pos: vec3<f32>, radius: f32,   // 16
  color: vec3<f32>, intensity: f32, // 16
};
struct LightBuffer { count: u32, _pad: vec3<u32>, lights: array<PointLight>; };
```

Max 32 lights on High, 16 Medium, 8 Low. Distance-culled each frame on CPU (rebuild a compact list; upload via `writeBuffer`).

#### 3.5 Material params (BG1)

```wgsl
struct MaterialParams {
  albedo: vec4<f32>,        // 0
  f0: vec3<f32>, roughness: f32, // 16
  metallic: f32,            // 32
  normalScale: f32,         // 36
  causticWeight: f32,       // 40
  triplanarScale: f32,      // 44
  _pad: vec3<f32>,          // 48
};
// size 64
```

Material IDs (u32): 0 stone, 1 gold leaf, 2 bronze patina, 3 terracotta, 4 teak, 5 coral, 6 silt, 7 bioluminescent.

#### 3.6 Caustics params

Folded into FrameUniforms (`causticScale/Speed/Intensity`) + per-material `causticWeight`. No separate buffer.

#### 3.7 Post params

```wgsl
struct PostParams {
  bloomIntensity: f32, vignette: f32, chromatic: f32, grain: f32, // 16
  wobbleAmp: f32, wobbleFreq: f32, time: f32, reducedMotion: f32, // 32
};
```
Passed as a uniform in the composite pass (BG0 reused or a small BG).

#### 3.8 Binding table

| BG | Binding | Type | Visibility | Resource |
|---|---|---|---|---|
| 0 | 0 | uniform buffer | VS+FS | FrameUniforms (512 B) |
| 0 | 1 | storage buffer (read) | FS | LightBuffer |
| 0 | 2 | sampler | FS | linear clamp sampler |
| 0 | 3 | texture (2D) | FS | shadow map (depth) — *or* BG3 |
| 1 | 0 | uniform buffer | FS | MaterialParams (64 B) |
| 1 | 1 | texture 2D | FS | normal detail (procedural LUT optional) |
| 1 | 2 | sampler | FS | linear repeat |
| 2 | 0 | uniform buffer (dynamic) | VS | ObjectUniforms (256 B stride) |
| 2 | 1 | storage buffer (read) | VS | Instance data |
| 3 | 0 | texture depth 2D | FS | shadow map |
| 3 | 1 | sampler (comparison) | FS | shadow sampler |

WGSL bind group declarations:

```wgsl
@group(0) @binding(0) var<uniform> frame: FrameUniforms;
@group(0) @binding(1) var<storage, read> lights: LightBuffer;
@group(0) @binding(2) var samp: sampler;
@group(1) @binding(0) var<uniform> mat: MaterialParams;
@group(2) @binding(0) var<uniform> obj: ObjectUniforms;
```

---

### 4. Materials & lighting

#### 4.1 PBR (Cook-Torrance GGX, affordable)

```wgsl
fn fresnelSchlick(cosTheta: f32, F0: vec3<f32>) -> vec3<f32> {
  return F0 + (1.0 - F0) * pow(clamp(1.0 - cosTheta, 0.0, 1.0), 5.0);
}
fn distributionGGX(N: vec3<f32>, H: vec3<f32>, roughness: f32) -> f32 {
  let a = roughness * roughness;
  let a2 = a * a;
  let ndh = max(dot(N, H), 0.0);
  let ndh2 = ndh * ndh;
  let denom = ndh2 * (a2 - 1.0) + 1.0;
  return a2 / (3.14159265 * denom * denom + 1e-6);
}
fn geometrySmith(N: vec3<f32>, V: vec3<f32>, L: vec3<f32>, roughness: f32) -> f32 {
  let r = roughness + 1.0;
  let k = (r * r) / 8.0;
  fn ggx(n: vec3<f32>, v: vec3<f32>, k: f32) -> f32 {
    let ndv = max(dot(n, v), 0.0);
    return ndv / (ndv * (1.0 - k) + k + 1e-6);
  }
  return ggx(N, V, k) * ggx(N, L, k);
}
```

BRDF: `Lo = (kd*(albedo/π) + (D*G*F)/(4*n·v*n·l+1e-4)) * radiance * n·l`. `kd = (1-F)*(1-metallic)`. F0 = mix(0.04, albedo, metallic). Gold leaf metallic=1, F0≈(1.0,0.85,0.57).

#### 4.2 Triplanar procedural normal mapping (WGSL)

```wgsl
fn hash3(p: vec3<f32>) -> f32 {
  var q = fract(p * 0.3183099 + 0.1);
  q *= 17.0;
  return fract(q.x * q.y * q.z * (q.x + q.y + q.z));
}
fn noise3(p: vec3<f32>) -> f32 {
  let i = floor(p); let f = fract(p);
  let u = f*f*(3.0-2.0*f);
  return mix(
    mix(mix(hash3(i), hash3(i+vec3(1,0,0)), u.x),
        mix(hash3(i+vec3(0,1,0)), hash3(i+vec3(1,1,0)), u.x), u.y),
    mix(mix(hash3(i+vec3(0,0,1)), hash3(i+vec3(1,0,1)), u.x),
        mix(hash3(i+vec3(0,1,1)), hash3(i+vec3(1,1,1)), u.x), u.y), u.z);
}
// derivative-based triplanar normal
fn triplanarNormal(p: vec3<f32>, N: vec3<f32>, scale: f32, strength: f32) -> vec3<f32> {
  let bp = p * scale;
  let w = pow(abs(N), vec3(4.0)); let ws = w.x + w.y + w.z + 1e-6; let wN = w / ws;
  // X face
  let nX = vec3(noise3(bp.yzx*1.0) - noise3(bp.yzx*1.0 + vec3(0.01,0,0)),
                0.0,
                noise3(bp.yzx*1.0) - noise3(bp.yzx*1.0 + vec3(0,0,0.01)));
  // Y face
  let nY = vec3(0.0,
                noise3(bp.xzy*1.0) - noise3(bp.xzy*1.0 + vec3(0,0.01,0)),
                noise3(bp.xzy*1.0) - noise3(bp.xzy*1.0 + vec3(0,0,0.01)));
  // Z face
  let nZ = vec3(noise3(bp.xyz*1.0) - noise3(bp.xyz*1.0 + vec3(0.01,0,0)),
                noise3(bp.xyz*1.0) - noise3(bp.xyz*1.0 + vec3(0,0.01,0)),
                0.0);
  let tN = normalize(nX*wN.x + nY*wN.y + nZ*wN.z);
  return normalize(mix(N, tN, strength));
}
```

Block joints: add a second noise at `scale*0.25` with higher contrast; chisel marks at `scale*4`. Erosion: subtract a low-frequency noise from height to modulate roughness.

#### 4.3 Detail normal blending & AO

- Detail normal: blend via `normalize(base + detail*strength)` (UDN method) or `blendNormals` (Whiteout).
- Macro/micro variation: multiply albedo by `0.85 + 0.3*noise3(p*0.05)` and roughness by `0.9 + 0.2*noise3(p*0.5)`.
- Curvature-ish AO from vertex color (baked in mesh gen): `ao = vertexColor.r`. Contact darkening at bases: in fragment, `darken = 1 - smoothstep(0, 0.6, (p.y - floorY))` mixed into albedo and roughness.

#### 4.4 Lights

- Sun (directional) + hemisphere ambient (sky color vs ground color lerp by `N.y*0.5+0.5`).
- Up to N point lights: sacred lamps (warm gold), bioluminescent (cyan). Distance-cull on CPU. Simple attenuation: `1/(1 + (d/r)^2)` with radius. No clustered (deferred); if >32, sort by distance and keep nearest 32.
- Shadow: one directional cascade, 1024² (High), 512² (Med/Low), tight frustum around camera (±60 m). Bias = 0.0008 (depth), normal offset = 0.02 m along normal. Underwater soft shadows: PCF 3×3, plus a subtle blur in composite. Cascade split: single cascade is enough for the swim band; if quality High, 2 cascades.

#### 4.5 Colour management

- All lighting in linear. Albedo textures (procedural) authored in sRGB → convert to linear on load (here: procedural generation multiplies by `pow(x,2.2)` already linear; document that all procedural colour constants are linear).
- ACES tonemap (Narkowicz fit) in composite.
- Output `bgra8unorm` (sRGB) via preferred format; if format is `bgra8unorm` the swapchain is sRGB-encoded automatically. Ensure `alphaMode: 'opaque'`.
- Exposure adjustable (default 1.0, quality chip).

---

### 5. Underwater signature effects

#### 5.1 Dual-layer Voronoi caustics (WGSL)

Projected onto upward-facing surfaces (world-space XZ), two animated Worley layers, `max`/screen blend, normal.y weighting, depth attenuation, chromatic edge.

```wgsl
fn worley(p: vec2<f32>) -> f32 {
  let i = floor(p); let f = fract(p);
  var d = 1.0;
  for (var y = -1; y <= 1; y++) {
    for (var x = -1; x <= 1; x++) {
      let g = vec2<f32>(f32(x), f32(y));
      let o = vec2<f32>(hash2(i + g), hash2(i + g + vec2(7.3, 2.9)));
      let r = g + o - f;
      d = min(d, dot(r, r));
    }
  }
  return sqrt(d);
}
fn hash2(p: vec2<f32>) -> f32 {
  return fract(sin(dot(p, vec2(127.1, 311.7))) * 43758.5453);
}

fn caustics(worldPos: vec3<f32>, N: vec3<f32>, time: f32, scale: f32, speed: f32) -> vec3<f32> {
  // only upward faces
  let w = smoothstep(0.3, 0.9, N.y);
  if (w < 0.01) { return vec3(0.0); }
  let xz = worldPos.xz * scale;
  let t = time * speed;
  let l1 = 1.0 - worley(xz + vec2(t*0.7, t*0.3));
  let l2 = 1.0 - worley(xz*1.37 - vec2(t*0.4, -t*0.6) + vec2(19.3, 7.1));
  var c = max(l1, l2);          // max blend
  c = pow(clamp(c, 0.0, 1.0), 2.2);
  // chromatic edge
  let r = pow(clamp(c + 0.05, 0.0, 1.0), 2.0);
  let g = c;
  let b = pow(clamp(c - 0.05, 0.0, 1.0), 2.4);
  // depth attenuation: shallow (near surface) stronger
  let depth = clamp((frame.waterLevel - worldPos.y) / 40.0, 0.0, 1.0);
  let atten = 1.0 - depth * 0.7;
  return vec3(r, g, b) * w * atten * frame.causticIntensity;
}
```

Add caustics to diffuse: `albedo += caustics(...) * mat.causticWeight`. Only materials with `causticWeight > 0` (stone, gold, terracotta). Coral/silt get 0.

#### 5.2 Turbidity fog (Beer–Lambert)

```wgsl
fn fogColor() -> vec3<f32> { return vec3(0.05, 0.18, 0.22); } // deep teal
fn applyFog(color: vec3<f32>, viewDist: f32, worldY: f32, sunDir: vec3<f32>, V: vec3<f32>) -> vec3<f32> {
  let depthBelow = clamp((frame.waterLevel - worldY) / 60.0, 0.0, 1.0);
  // extinction per channel
  let ext = vec3(0.08, 0.045, 0.03) * (1.0 + depthBelow * 0.6);
  let trans = exp(-ext * viewDist);
  // in-scatter: sun direction
  let sunAlign = clamp(dot(normalize(V), sunDir), 0.0, 1.0);
  let inScatter = fogColor() * (0.3 + 0.7 * sunAlign) * (1.0 - trans);
  return color * trans + inScatter;
}
```

Apply in fragment before output. Also apply to sky dome.

#### 5.3 Volumetric god-rays

Method: **radial blur over a mask** (performant, mobile-friendly). Steps:
1. Render a low-res mask (1/2 or 1/4) of occluders: sky-facing surfaces? Actually mask = sun disk + architecture silhouette occlusion. Cheapest: render depth of scene into a small depth texture, then in a fullscreen pass compute ray visibility from sun screen position: march along view ray, sample depth, accumulate where depth > ray depth (air/water gap). Simpler acceptable method: **screen-space radial blur of a bright "sun" mask** generated by rendering the sky dome + a threshold, then occluding by depth.
2. Radial blur: 12–16 samples along direction from pixel to sun screen pos, weighted by distance, animated by `time`.
3. Composite additively with intensity 0.15–0.35, tinted warm white/cyan.

```wgsl
// radial blur pass
@fragment
fn fsGodRay(in: VSOut) -> @location(0) vec4<f32> {
  let sunScreen = frame.sunScreenPos; // xy in 0..1, z=visible
  let dir = (in.uv - sunScreen.xy) * (1.0/16.0);
  var acc = 0.0;
  var uv = in.uv;
  for (var i = 0; i < 16; i++) {
    acc += textureSample(maskTex, samp, uv).r;
    uv -= dir;
  }
  acc /= 16.0;
  let d = length(in.uv - sunScreen.xy);
  let falloff = exp(-d*2.2);
  return vec4(vec3(acc * falloff), acc * falloff);
}
```

Occlusion by architecture comes from the depth-tested mask. Noise animation: multiply mask by `0.85 + 0.15*sin(time*0.7 + uv.x*20)`.

Cheap path (Low preset): disable god-rays entirely or single-pass 8-sample.

#### 5.4 Kelp / particles / fish

- Kelp: instanced ribbons (8–12 segments) with vertex-shader sway: `pos.xz += sin(time*0.6 + seed + pos.y*0.4)*0.35`; normal recomputed. Alpha-tested leaves.
- Marine snow: instanced billboards (camera-facing quads), 2000 (High) / 800 (Med) / 300 (Low). Drift with current: `pos += current * dt; wrap in box`.
- Fish shoals (optional): instanced simple fish, 200 (High). Skip on mobile Low.
- All instanced via storage buffer + `drawIndexed` with `instanceCount`.

#### 5.5 Bloom

- Threshold extract at 1/2 res: `max(0, luminance - threshold)`.
- Downsample mip chain 1/2 → 1/4 → 1/8 → 1/16 (Karis average or simple box).
- Gaussian blur (separable, 9-tap) per mip.
- Upsample with additive blend.
- Composite: `color + bloom * intensity` (intensity 0.4–0.7). Cap bloom contribution to avoid haze: `bloom = min(bloom, 0.6)`.

#### 5.6 Post

- Vignette: `1 - smoothstep(0.4, 0.9, dist from centre)` × 0.35.
- Chromatic aberration: sample RGB at slightly offset UVs (±0.0015), only at edges.
- Film grain: optional, `hash(uv+time)*0.03`, toggle.
- Underwater wobble: UV distortion `sin(time*1.2 + uv.y*8)*0.002` (reduced-motion disables).
- Reduced-motion toggle disables wobble, caustic motion (freeze time for caustics), and head bob.

---

### 6. Performance budget & mobile tiers

#### 6.1 Targets

| Metric | Desktop High | Desktop Med | Mobile High | Mobile Low |
|---|---|---|---|---|
| Frame time | ≤16.7 ms (60 fps) | ≤16.7 ms | ≤33 ms (30 fps) | ≤33 ms |
| DPR cap | 1.5 | 1.25 | 1.25 | 1.0 |
| MSAA | 4x | 2x | 2x | off |
| Shadow map | 1024² | 512² | 512² | off (or 256²) |
| Draw calls | ≤120 | ≤90 | ≤70 | ≤50 |
| Triangles | ≤250k | ≤150k | ≤120k | ≤60k |
| Transparent overdraw | ≤2 layers avg | ≤2 | ≤1.5 | ≤1 |
| Particles (snow) | 2000 | 1200 | 800 | 300 |
| Fish | 200 | 100 | 50 | 0 |
| Kelp instances | 120 | 70 | 40 | 20 |
| Caustic update | every frame | every frame | every 2 frames | every 3 frames |
| Bloom mips | 4 | 3 | 2 | 0 (threshold only) |
| God rays | on (16 samp) | on (8 samp) | on (8 samp) | off |
| Point lights | 32 | 16 | 12 | 6 |

#### 6.2 Auto-detection heuristics

```js
function detectPreset(adapter, device, isMobile) {
  const info = adapter.info ?? {};
  const vendor = (info.vendor || '').toLowerCase();
  const arch = (info.architecture || '').toLowerCase();
  // mobile
  if (isMobile) {
    if (device.limits.maxTextureDimension2D >= 4096 && !/adreno 5|powervr|malit/i.test(arch)) return 'mobile-high';
    return 'mobile-low';
  }
  // desktop
  if (/nvidia|amd|radeon/i.test(vendor) && device.limits.maxStorageBufferBindingSize >= (1<<24)) return 'desktop-high';
  return 'desktop-med';
}
```

Runtime downgrade: moving average frame time over 60 frames; if p95 > target×1.3 for 3 consecutive seconds, drop one tier (disable god-rays → reduce particles → reduce MSAA → reduce DPR). Never auto-upgrade during a session (user can in menu).

#### 6.3 Pipeline count

Keep pipeline variants minimal: opaque PBR, transparent, sky dome, particle billboard, shadow depth, fullscreen post (bloom extract/down/up/composite/godray). Total ≤ 12 pipelines. Use shader permutations via `#define`-free constants in WGSL (separate shader modules) only where needed; prefer uniform flags.

---

### 7. Robustness

#### 7.1 WGSL validation traps

- **Alignment:** `vec3` in uniform buffers is 16-byte aligned in WGSL. Always pad to `vec4` in uniform structs (storage buffers use std430-like, `vec3` = 12 bytes but arrays must be aligned to element size; prefer vec4).
- **Uniform vs storage:** large arrays (lights, instances) must be `storage, read`, not uniform. Uniform buffer max size often 16–64 KB.
- **Sampler bindings:** every `textureSample` needs a sampler binding; comparison samplers separate for shadows.
- **Texture sample types:** declare `texture_2d<f32>` for float textures, `texture_depth_2d` for depth; mismatched sample type = validation error.
- **Dynamic offsets:** buffer size must be multiple of `minUniformBufferOffsetAlignment` (usually 256). Stride 256 for ObjectUniforms.
- **Buffer usage flags:** include `COPY_DST` for writeBuffer targets; `RENDER_ATTACHMENT` for textures; `TEXTURE_BINDING` for sampled.

#### 7.2 Pipeline creation error handling

Wrap each `createRenderPipeline`/`createRenderPipelineAsync` in try/catch + error scope. On failure: log, show capability error, attempt simplified pipeline (no MSAA, fewer targets). `createRenderPipelineAsync` preferred to avoid jank.

#### 7.3 Device loss & context

- `device.lost` promise → show overlay, retry boot after 1.5 s, max 2 retries then WebGL2 fallback.
- Canvas 0-size: guard `if (w<1||h<1) return;` in resize; defer configure.
- Tab visibility: pause RAF loop; resume; don't accumulate dt.
- Audio unlock: Web Audio context created on first user gesture; resume on interaction.

#### 7.4 iOS Safari WebGPU caveats

- WebGPU on iOS Safari 26+ (2026). Feature-detect; if missing → fallback.
- `requestAdapter` may require a user gesture on some builds; call from "Dive In" click handler as a fallback path.
- DPR can be 3 on iPhone; cap to 1.25 mobile.
- `backdrop-filter` heavy; avoid on mobile (see §14).
- Touch: prevent default on canvas; `touch-action: none`.

#### 7.5 Memory pressure

- Dispose intermediate textures on resize before recreating.
- Reuse command encoders/buffers per frame (allocate once).
- No per-frame allocations in render loop: pre-allocate arrays, use typed arrays, write via `device.queue.writeBuffer`.
- Cap geometry buffers; use LOD (doc 03).

---

## PART B — UX / NAVIGATION

### 8. Control architecture

One action layer: an `intent` object consumed by the sim, fed by keyboard/mouse/touch/gamepad.

```js
const intent = {
  move: { x:0, z:0 },   // -1..1 each
  look: { dx:0, dy:0 }, // accumulated this frame
  ascend: 0, descend: 0, boost: false,
  fastTravel: null,       // district id or null
  toggleSonar: false, toggleHud: false, pause: false,
};
```

State machine: `boot → menu → exploring → paused → travelling → codex`. Transitions:
- boot → menu (after assets/pipelines ready)
- menu → exploring ("Dive In")
- exploring ↔ paused (Esc)
- exploring → travelling (fast travel) → exploring (after 1.8 s ease)
- exploring ↔ codex (lore panel open)

Prevent stuck keys: on `window blur` / `visibilitychange`, clear all pressed keys and intent. Pointer lock lifecycle: request on canvas click; on `pointerlockchange` update `locked` flag; on Esc release, show cursor, open pause if fully exited.

Touch identifier tracking: store `moveTouchId`, `lookTouchId`; handle `touchstart/move/end/cancel`. Multi-touch: move + look + ascend can be simultaneous — use identifier sets, never assume single touch. Ascend/descend buttons are separate touches.

Update loop:

```js
let last = performance.now();
function frame(now) {
  requestAnimationFrame(frame);
  if (paused) { renderStill(); return; }
  let dt = (now - last) / 1000;
  last = now;
  dt = Math.min(dt, 0.1); // clamp
  if (document.hidden) { dt = 0; }
  input.sample(intent, dt);   // accumulate look deltas
  sim.update(intent, dt);
  camera.update(dt);
  renderer.render(frameUniforms);
  intent.look.dx = 0; intent.look.dy = 0;
  intent.fastTravel = null;
}
```

Event table:

| Event | Handler |
|---|---|
| keydown | set key state; fast-travel 1–6; M/H/Esc |
| keyup | clear key state |
| blur | clear all keys + intent |
| mousedown (canvas) | requestPointerLock |
| mousemove | if locked, accumulate look delta |
| touchstart | classify by side; store id |
| touchmove | update stick vectors |
| touchend/cancel | release id; reset vector |
| resize | resize canvas/HUD |
| visibilitychange | pause/resume |

---

### 9. Desktop navigation feel

Constants:
- maxSpeed = 18 m/s; boostMultiplier = 2.2; accel = 9 (m/s²); drag = 4.5 (1/s); verticalSpeed = 10 m/s; mouseSensitivity = 0.0022 rad/px.
- Pitch clamp ±85° (1.483 rad).
- Travel easing: cubic ease-in-out over 1.8 s: `t<0.5 ? 4t³ : 1 - (-2t+2)³/2`.
- FOV kick on boost: base FOV 70°, +6° while boosting (lerp 0.15/frame).
- Head bob: optional, amplitude 0.06 m, freq 2.2×speed; disabled by reduced-motion.
- Collision: slide response (project velocity onto plane normal), floor snap (raycast down to floor + 1.7 m), ceiling clamp at surface-1.0 m.

```js
// planar movement
const fwd = camera.forwardPlanar(); // xz
const right = camera.rightPlanar();
let wish = new Vec3();
wish.addScaled(fwd, intent.move.z);   // W=+1 z
wish.addScaled(right, intent.move.x);  // D=+1 x
if (wish.length() > 1) wish.normalize();
const target = wish.scale(maxSpeed * (intent.boost ? boostMultiplier : 1));
vel.x += (target.x - vel.x) * (1 - Math.exp(-accel*dt));  // accel
vel.z += (target.z - vel.z) * (1 - Math.exp(-accel*dt));
// drag when no input
if (wish.length() < 0.01) { vel.x *= Math.exp(-drag*dt); vel.z *= Math.exp(-drag*dt); }
// vertical
vel.y = intent.ascend*verticalSpeed - intent.descend*verticalSpeed;
// clamp swim band
pos.y = clamp(pos.y, -70, -4);
```

Responsive, not floaty: accel 9 (reaches 90% in ~0.25 s), drag 4.5 (stops in ~0.22 s). Boost FOV kick gives punch.

---

### 10. Mobile navigation

- Dual virtual thumbsticks. Geometry: left stick fixed at bottom-left (x=24+inset, y=screenH-24-inset from bottom), right stick dynamic origin (starts at touch point in right half). Radius 64 px, knob 28 px, dead zone 0.14 (of radius).
- Alternative mode (setting): drag-look on entire right half + fixed left stick. Default dual sticks; expose toggle in menu.
- Simultaneous touches: up to 4. Ascend/descend buttons 48×48 px, bottom-right cluster, above stick. Boost button 56 px. District sheet button top-right or bottom-right.
- Orientation: landscape preferred; portrait supported with controls repositioned to bottom corners and HUD top bar slim. Listen `orientationchange`/`resize`.
- Safe-area insets: use `env(safe-area-inset-*)` in CSS; pad stick centres by max(inset, 16).
- Haptics: `navigator.vibrate(8)` on button press if available (short, optional, respect reduced-motion).
- Prevent browser gestures: `touch-action: none` on canvas and control elements; `overscroll-behavior: none` on html/body; `user-scalable=no` in viewport (already). `-webkit-touch-callout: none`.

Thumb-zone diagrams (ASCII):

```
Landscape:
┌─────────────────────────────────────────────┐
│ [title]                      [depth][fps]   │
│                                             │
│                                             │
│   ○ left stick              ○ right stick   │
│     (move)                    (look)         │
│                          [▲asc][▼desc][boost]│
│ [district sheet btn]                        │
└─────────────────────────────────────────────┘
Portrait:
┌──────────────────┐
│ [title]   [fps]  │
│                  │
│                  │
│ ○ left           │
│   (move)         │
│         ○ right  │
│         (look)   │
│ [▲][▼][boost]    │
│ [districts ▾]    │
└──────────────────┘
```

---

### 11. HUD & information architecture

ASCII wireframe (desktop):

```
┌──────────────────────────────────────────────────────────────┐
│ Swarna-Dwaraka · Depth 28.0m · Outer Harbor     [Sound][Menu]│  top bar
│ ◉ live   district · coords                                    │
├──────────────────────────────────────────────────────────────┤
│                                                              │
│   [lore card]                                    [sonar 300m]│
│   left                                     right (collapsible)│
│                                                              │
│                         (+) reticle                          │
│                    "Press E to inspect"                      │
│                                                              │
├──────────────────────────────────────────────────────────────┤
│  [1 Citadel][2 Temple][3 Harbor][4 Ghats][5 Guilds][6 Res.]  │ bottom dock
└──────────────────────────────────────────────────────────────┘
```

Mobile: top bar slim (title + depth + fps chip), sonar collapses to a toggle button (opens fullscreen sheet), district bar → "Districts" button opening a bottom sheet, lore card bottom sheet.

Layers:
- Top-left: title/eyebrow + district name.
- Top-right: depth, speed, compass, FPS/quality chip.
- Bottom centre: district fast-travel bar (1–6); collapsed on mobile into sheet button.
- Left: lore/codex card; right: sonar map (300 m) with pips, sweep, heading; collapsible.
- Centre: reticle, interaction prompt, district arrival toast.
- Menu/pause card: title, lore blurb, controls, quality selector, reduced motion, audio, resume/explore.

HUD collapse (`H`): fades HUD to opacity 0, pointer-events none; show `#zenRestore` button top-right. Mobile auto-hide after 4 s of no input; tap to show.

z-index: canvas 0, vignette 2, reticle 6, HUD 10, panels 20, menu 30, boot/fallback 60. pointer-events: HUD container `none` by default; interactive children `auto`.

Accessibility:
- Contrast ≥ 4.5:1 for text.
- Font sizes: min 12 px mobile, 13 px desktop; district names 14.
- Focus rings: `outline: 2px solid var(--cyan); outline-offset: 2px`.
- Keyboard nav through menu buttons (Tab/Enter).
- Reduced motion: disable wobble, caustic animation, head bob, transitions shortened.
- Colour-blind-safe sonar: pips use shape + label, not colour alone (district icons).
- Screen-reader labels: `aria-label` on all buttons; `aria-live="polite"` on lore/toast.
- No reliance on colour alone for state (use icon + text).

---

### 12. Sonar map & telemetry

- Canvas 2D overlay (existing approach), 236×236 desktop, 88×88 mobile collapsed. Redraw at 15–20 Hz (every 3–4 frames), not every frame. Use `requestAnimationFrame` gate with accumulator.
- World-to-map: scale = mapRadius / 300 m (150 px / 300 m = 0.5 px/m). Centre on camera XZ. Rotate map by -heading so north up.
- District pips: positions from registry; nearest district detection by distance to centres.
- Landmark beacons: from worldbuilding doc (lighthouses, temples).
- Depth readout: `camera.y` → depth = waterLevel - y.
- Speed: horizontal velocity magnitude.
- Compass: heading degrees, N up.
- Offscreen district labels: if a district pip is outside the map radius, draw a clamped edge marker with arrow.

Performance: cache the static map (district rings, grid) to an offscreen canvas; redraw only dynamic (player, sweep, pips) each update.

---

### 13. First-run & onboarding

Boot sequence:
1. Load page → show `#bootPanel` with progress.
2. Probe WebGPU; on ready, show title card (existing menu) with "Dive In".
3. Audio unlock on first gesture (create/resume AudioContext).
4. "Click to dive" → request pointer lock; if denied, show hint "Click canvas to look around" and keep mouse-look via drag fallback.
5. 3-step control hint overlay (desktop vs touch auto-detected): (1) WASD/drag to swim, (2) mouse/right-stick to look, (3) Space/C or buttons for depth. Auto-dismiss after 8 s or on first movement.
6. First 20 seconds: camera starts at harbor gate looking toward temple skyline (position ~(0, -4, +200) looking north-west). Ensures hero shot.
7. Graceful permission/pointer-lock failure: never block; provide drag-look fallback.
8. Resume state: store last position/district/quality in `localStorage` (optional, v1.1); v1 starts fresh.
9. Error screens: WebGPU unavailable → compatibility screen (§1.4); device lost → retry overlay; WebGL2 fallback badge.

---

### 14. UI visual system

Type scale (px): 11 (caption), 13 (body), 14 (label), 16 (title sm), 20 (title), clamp 1.9–3.0 rem (hero). Serif display for titles (`--serif`), sans for UI.

Colours (CSS custom properties, extend existing):
```css
:root {
  --bg: #020b14;
  --glass: rgba(4, 20, 32, 0.66);
  --glass-strong: rgba(3, 14, 24, 0.88);
  --border: rgba(120, 224, 232, 0.24);
  --border-gold: rgba(230, 192, 118, 0.42);
  --text: #eaf6f8;
  --muted: #8cb8c5;
  --gold: #e6c076;
  --cyan: #66e8e8;
  --magenta: #d46cff;
  --teal-deep: #03101c;
  --danger: #ff6b6b;
  --success: #66e8a8;
}
```

Spacing: 4/8/12/16/24/32. Border radius: 8 (chips), 12 (cards), 14 (menu). Blur budgets: desktop `backdrop-filter: blur(18px)` on menu only; HUD glass uses solid semi-transparent bg (no blur) to save GPU. Mobile: **no backdrop-filter** (fallback to solid `rgba(3,14,24,0.92)`). Provide `@supports (backdrop-filter: blur(1px))` gate.

Transitions: 0.2 s ease for UI, 0.65 s cubic-bezier(0.22,1,0.36,1) for menu. Icons: inline SVG, 20×20, stroke 1.5.

Component recipes:
- `.glass-card`: bg var(--glass-strong), border 1px var(--border), radius 12, padding 16.
- `.gold-rule`: 1px height, linear-gradient(90deg, transparent, var(--gold), transparent).
- `.chip`: bg rgba(102,232,232,0.12), border 1px var(--border), radius 999, padding 2px 8px, font 11px.
- `.btn`: bg var(--glass), border 1px var(--border), radius 8, padding 8px 12px; hover border-color var(--cyan).

---

### 15. Testing & acceptance

#### 15.1 Test matrix

| Platform | Browser | Expected |
|---|---|---|
| Desktop Win/Mac | Chrome/Edge 121+ | WebGPU 60 fps High |
| Desktop | Firefox (WebGPU) | WebGPU 60 fps |
| Desktop | Safari 18+ | WebGPU or fallback |
| Mobile iOS | Safari 26+ | WebGPU 30 fps or WebGL2 |
| Mobile Android | Chrome | WebGPU 30–60 fps |
| Any | No WebGPU | WebGL2 fallback, badge shown |

#### 15.2 WebGPU validation clean

- No uncaptured errors in console on load/travel/pause.
- `pushErrorScope('validation')` around pipeline creation returns null.
- No alignment warnings.

#### 15.3 Control parity checklist

- [ ] WASD + mouse look works desktop.
- [ ] Touch dual sticks work mobile.
- [ ] Ascend/descend both platforms.
- [ ] Boost both.
- [ ] Fast travel 1–6 desktop; district sheet mobile.
- [ ] M sonar, H HUD, Esc pause both (mobile: buttons).
- [ ] Pointer lock + drag fallback.
- [ ] No stuck keys on blur.

#### 15.4 Frame-time targets

- Desktop High: p95 frame time ≤ 16.7 ms over 60 s swim.
- Mobile: p95 ≤ 33 ms.

#### 15.5 Responsive breakpoints

- Desktop: ≥ 901 px width.
- Tablet: 601–900 px.
- Mobile: ≤ 600 px.
- Orientation handling for all.

#### 15.6 No scroll/zoom, pointer lock, audio, travel, HUD collapse, fallback screen

Manual checks: page doesn't scroll on touch; pinch doesn't zoom; pointer lock releases on Esc; audio plays after gesture; travel completes in 1.8 s; HUD collapses and restores; fallback screen shows when WebGPU disabled (test via `chrome://flags` or `navigator.gpu = undefined`).

#### 15.7 Manual QA script (numbered)

1. Open page in Chrome desktop. Expect boot panel → title card within 3 s.
2. Click "Dive In". Expect pointer lock, camera at harbor gate, temple skyline visible.
3. Hold W 3 s. Expect smooth forward swim, no jitter.
4. Move mouse. Expect look, pitch clamped.
5. Press Space then C. Expect ascend/descend.
6. Press Shift while W. Expect speed increase + FOV kick.
7. Press 2. Expect travel to temple in 1.8 s, arrival toast.
8. Press M. Expect sonar focus.
9. Press H. Expect HUD collapse, zenRestore visible.
10. Press Esc. Expect pause menu, pointer released.
11. Resize window. Expect no context loss, smooth.
12. Open on mobile (or device emulation). Expect touch controls, no scroll.
13. Disable WebGPU (flag). Expect fallback screen + WebGL2 badge.
14. Toggle reduced motion. Expect caustic motion + wobble off.

---

## Handoff summary (12 bullets for main agent)

1. Implement WebGPU first: probe `navigator.gpu`, async adapter/device, configure canvas; never synchronous GL. Provide WebGL2 fallback rendering same meshes.
2. Render graph: shadow (optional) → HDR MSAA scene → transparent → bloom mip chain → composite/tonemap. Formats: `rgba16float` color, `depth32float` depth, `bgra8unorm` swapchain.
3. Uniform buffers: FrameUniforms 512 B (padded vec4s), ObjectUniforms 256 B stride (dynamic offset), Instance/Light storage buffers. Bind groups 0–3 per binding table.
4. PBR GGX with 8 materials; triplanar procedural normal (WGSL provided); vertex-colour AO; contact darkening.
5. Caustics: dual Voronoi, world-XZ projection, normal.y weight, depth attenuation, chromatic edge. Fog: Beer–Lambert per-channel. God-rays: radial blur mask. Bloom + post (vignette, CA, wobble, grain) with reduced-motion toggle.
6. Tiers: DPR 1.5/1.25, MSAA 4/2/off, particles 2000/800/300, auto-downgrade on frame time. ≤12 pipelines.
7. Robustness: alignment padding, storage for large arrays, error scopes, device-lost retry→fallback, visibility pause, iOS caveats.
8. Controls: single `intent` layer, state machine, dt clamp 0.1, blur clears keys, pointer lock lifecycle, touch id tracking, multi-touch.
9. Desktop feel: maxSpeed 18, boost 2.2×, accel 9, drag 4.5, vertical 10, sensitivity 0.0022, pitch ±85°, travel 1.8 s cubic, FOV kick +6°.
10. Mobile: dual sticks r=64, dead zone 0.14, dynamic right origin, safe areas, touch-action none, haptics optional, orientation handling.
11. HUD: top bar, district dock, lore card, sonar (redraw 15–20 Hz), reticle, menu, collapse (H), mobile auto-hide, accessibility (contrast, focus rings, reduced motion, colour-blind-safe pips).
12. Top 5 WebGPU pitfalls to avoid: (1) un-padded vec3 in uniform buffers causing validation errors; (2) uniform buffers for large arrays hitting size limits — use storage; (3) forgetting `COPY_DST`/`RENDER_ATTACHMENT` usage flags; (4) calling `context.configure` before device creation or on every frame; (5) not handling `device.lost` / tab visibility, leading to frozen or crashed sessions. Also: never allocate per-frame; reuse encoders and typed arrays.
