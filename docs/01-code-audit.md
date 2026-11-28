# Code Audit — The Abyssal Kingdom (Source Build)

**Source:** `the_abyssal_kingdom_explore_submerged_swarna_dwaraka.html` (2,635 lines, 129,567 bytes, single file)
**Audit date:** 2026-11-23
**Auditor:** Sub-Agent 1 (Codebase & Pipeline Auditor)
**Contract:** `docs/00-project-brief.md`

---

## 1. Executive Summary

- The current build is a **single-file WebGL2 underwater exploration experience** (lines 1105–1110): `canvas.getContext('webgl2', …) || canvas.getContext('webgl', …)`, with an `OES_element_index_uint` fallback for WebGL1 (line 1110). No WebGPU code exists anywhere.
- Its strongest, worth-preserving ideas: (a) the **cinematic HUD vocabulary** — translucent deep-teal glass, gold rules, serif display type, sonar radar, district beacons, lore drawer (CSS lines 129–293, 309–336); (b) the **procedural world-generation architecture** — a single `MeshBuilder` accumulating interleaved vertex streams (lines 744–1100) and 8 GLSL shaders with per-pass draw calls (lines 1127–1476); (c) the **lore copy and district metadata** in `DISTRICTS` (lines 471–580), which is rich and authentic; (d) the **live sonar radar** (`drawRadar`, lines 2363–2399) and projected beacon overlay (lines 2612–2625); (e) the **Web Audio graph** (lines 2027–2104) with ambient rumble, harmonic drone, whale calls, chimes.
- **Root cause of the blocky look:** every architectural form is composed of axis-aligned boxes. `addBox` (lines 771–792) is the dominant primitive; `addShikhara` (845–906) builds its curvilinear spire as 20 stacked `addBox` calls of shrinking width (line 880), and `addKirtiTorana` (908–931) builds its arch as 16 rotated boxes (line 929). There are no lathe/loft/spline surfaces, no bevels, no normal maps.
- **Root cause of missing WebGPU:** zero references to `navigator.gpu`, `GPUAdapter`, `GPUDevice`, WGSL, `GPUCanvasContext.configure`, or async adapter negotiation. The init path is fully synchronous WebGL (lines 1105–1110) and the fallback screen is hard-coded to "WebGL Context Unavailable" (lines 457–462). On a WebGPU-capable browser today the code still creates a WebGL2 context and runs the GLSL pipeline unchanged.
- **District ID mismatch with the brief:** source uses `harbor, bazaar, palace, temple, kunda, grotto` (lines 473, 491, 509, 527, 545, 563); brief canonical IDs are `citadel, temple, harbor, ghats, guilds, residential`. The rebuild must remap IDs/centres per brief §3.
- **Camera math is workable but incomplete:** yaw/pitch representation with `targetYaw/targetPitch` damping (lines 2456–2458), camera-relative movement (2461–2472), single-axis floor collision (2491–2493), no vertical walls/props collision, no walk mode.
- **Geometry budget is large but uninstanced:** 1,000 marine-snow points, 280 fish (50+45+45+55+35+50 fish × ~46 template verts ≈ 12,880 verts), 6 mantas, 24 jellyfish, plus the world mesh (one giant indexed buffer). No instancing, no LOD, no frustum culling in the draw loop (lines 2522–2610 draw everything every frame).
- **Mobile handling is CSS-only plus a 5-button touch pad** (lines 295–307, 435–447): no virtual sticks, no safe-area insets, no orientation handling; touch "look" is drag-on-canvas only.
- **Audio is gated behind a user gesture** (`toggleAudio`, line 2094) and uses `AudioContext` resume (line 2097) — good pattern to keep.

---

## 2. File Anatomy

| Region | Lines | Notes |
|---|---|---|
| `<head>`, meta, viewport | 1–7 | `width=device-width, initial-scale=1.0` only |
| CSS `:root` + reset | 8–29 | 19 design tokens (gold/cyan/magenta/serif/sans) |
| Canvas + vignette + reticle | 31–51 | `#glCanvas`, `#reticle` |
| Start menu CSS + DOM | 53–69, 345–369 | glass card, controls grid, quality buttons |
| HUD CSS (top bar, telemetry, buttons) | 129–166 | `.top-bar`, `.telemetry`, `.hud-btn` |
| District toast / radar / beacons / lore CSS | 167–269 | `#districtToast`, `#radarWrap`, `#beaconsLayer`, `#lorePanel` |
| Bottom dock / waypoints / swim-hint | 270–293 | `.bottom-dock`, `.waypoints` |
| Touch pad CSS + DOM | 295–307, 435–447 | `#touchPad` (hidden until 900px) |
| Mobile media query | 321–336 | `@media (max-width: 900px)` |
| Fallback error CSS + DOM | 315–319, 457–462 | "WebGL Context Unavailable" |
| `DISTRICTS` data array | 471–580 | 6 districts, see §3 |
| Math helpers (V3, M4, invertMat4, noise) | 585–739 | perspective/lookAt/project |
| `terrainHeight` | 696–739 | fbm2 + 8 district plateaus |
| `MeshBuilder` class | 744–1100 | addTri/Quad/Box/Frustum/Amalaka/Pillar/Shikhara/Torana/Ship/Haveli/Arch/Anchor/Viaduct/build |
| WebGL init + 8 shaders | 1105–1476 | `progSky`, `progWorld`, `progFlora`, `progRay`, `progFish`, `progManta`, `progJelly`, `progPart` |
| World construction (districts A–I) | 1478–1721 | 9 sections |
| Flora builders + zones | 1723–1833 | kelp, lotus, coral fans, 9 zones |
| God rays | 1834–1869 | 11 ray specs × 2 |
| Marine fauna | 1871–1994 | fish, mantas, jellyfish, particles |
| Camera state + physics | 2003–2022, 2439–2494 | `state`, render loop |
| Web Audio | 2027–2104 | ambient + whale + chime |
| UI wiring, beacons, waypoints, lore, travel | 2109–2358 | `openLore`, `startTravel`, `travelToDistrict` |
| Radar renderer | 2363–2399 | `drawRadar` |
| Render loop + resize + attribute binding | 2404–2629 | `render(now)` |
| `window.__ABYSSAL__` QA handle | 2332–2358 | diveIn/travelTo/getState |

**Duplicated/dead code:**
- `addFrustum` is used both as cylinders (pillars) and as cones; no `addCylinder`/`addSphere` exists.
- `addBox` accepts `rotX` but most call sites pass 0 (only ship/anchor use tilt).
- `state.keys` uses both `KeyX` codes and legacy `'Space'`/`'KeyW'` strings inconsistently in touch pad (line 2240–2247 adds `'KeyW'` etc., matching keyboard handler codes — OK, but `'Space'` vs `'Space'`).
- `quality` low/med/high only changes DPR clamp (line 2405); no geometry LOD switch despite `addShikhara(..., detailLevel)` supporting 9 vs 20 tiers (line 871) — call sites hardcode level 1 or 2 (lines 1620, 1632–1637) and never adapt to `state.quality`.
- `matType` channel is a float in `aMat.x` used as categorical 0..6 (lines 1196, 1204–1250); no enum constants.
- Distant skyline shikharas (line 1707) reuse `addShikhara(..., 1)` — same box-stack silhouette repeated.
- `resetSwimmer` hard-codes harbor spawn (line 2205); no per-district reset.

---

## 3. Current Feature Inventory

### 3.1 Districts (DISTRICTS, lines 471–580)

The source defines **six** districts with these exact fields (id, num, short, name, tag, depth, era, pos, beaconPos, spawnPos, spawnYaw, spawnPitch, color, quote, body, history). Coordinates are world-space `[x, y, z]` in a ~300 m map, **not** the brief's canonical metres frame.

| # | id | name (short) | pos | beaconPos | spawnPos | spawnYaw/Pitch | color | depth |
|---|---|---|---|---|---|---|---|---|
| 1 | `harbor` | Maritime Harbor & Sunken Trade Galley (Harbor & Wreck) | `[14, 4.5, 76]` | `[14, 11.5, 76]` | `[0, 11.0, 99]` | -0.22 / -0.16 | `#66e8e8` | 29.4 m |
| 2 | `bazaar` | The Sunken Bazaar & Courtyard Quarter (Sunken Bazaar) | `[-42, 6.0, 28]` | `[-42, 13.5, 28]` | `[-34, 9.6, 44]` | 0.42 / -0.14 | `#e6c076` | 33.2 m |
| 3 | `palace` | The Rajmahal — Royal Palace Terraces (Royal Palace) | `[52, 9.5, 6]` | `[52, 18.5, 6]` | `[24, 14.5, 28]` | -0.92 / -0.10 | `#f0c878` | 32.0 m |
| 4 | `temple` | The Mahamandira & Sacred Precinct (Great Shikhara) | `[0, 15.0, -28]` | `[0, 24.5, -28]` | `[14, 13.5, 4]` | 0.42 / 0.04 | `#ffd984` | 36.8 m |
| 5 | `kunda` | The Sunken Kunda & Stepwell Terrace (Sunken Kunda) | `[-46, 2.5, -22]` | `[-46, 10.5, -22]` | `[-28, 12.0, -6]` | 0.85 / -0.22 | `#5ce8e2` | 40.5 m |
| 6 | `grotto` | The Abyssal Garden & Violet Coral Grotto (Abyssal Garden) | `[-56, 5.5, -68]` | `[-56, 15.5, -68]` | `[-36, 12.8, -46]` | 0.72 / -0.18 | `#d46cff` | 43.2 m |

Lore copy is long-form and high quality (e.g. temple quote line 540: "When the ocean rose over the golden spires, the central sanctum did not perish—it became a lantern for the abyss."). **Carry all `quote/body/history` strings forward verbatim** into the canonical district set, remapping IDs.

### 3.2 Camera model and math

- State (lines 2003–2022): `pos[3]`, `vel[3]`, `yaw`, `pitch`, `targetYaw`, `targetPitch`, `travel`, `keys`, `hoveredDistrict`, `selectedDistrict`, `currentDistrictId`, `zenMode`, `audioOn`, `menuOpen`, `quality`, `time`.
- Yaw convention (comment line 2010): `0 = looking -Z (North toward Temple)`. Forward vector (line 2461): `fwd = [-sin(yaw)*cos(pitch), sin(pitch), -cos(yaw)*cos(pitch)]`; right (2462): `[cos(yaw), 0, -sin(yaw)]`. So +X east, +Z south — matches brief §2.
- Smoothing (lines 2457–2458): `yaw += (targetYaw - yaw) * min(1, dt*10.0)`; pitch likewise; clamped ±1.15 rad (2269, 2275).
- Input (2264–2292): pointer-lock path uses `e.movementX/Y * 0.0026/0.0024`; drag path uses delta * 0.0042/0.0036. Wheel (2283–2292) pushes velocity along view.
- Movement (2463–2486): keys W/S/A/D/Arrows, Space/E ascend, C/Q descend, Shift boost; accel 42 (boost) / 22 (normal); drag `exp(-dt*3.2)`; velocity integration.
- Collision (2488–2494): clamp X/Z to ±118; floor `terrainHeight(x,z)+2.0` (swimmer stays 2 m above seabed); ceiling 36. **No prop/wall collision, no walk mode, no gravity.**
- Fast-travel (2167–2177, 2447–2454): cubic ease `t*t*(3-2t)` over `dt*0.85` (≈1.18 s), lerps pos/yaw/pitch. Also radar-click travel (2325–2330) and `__ABYSSAL__.travelTo` instant teleport (2339–2342).
- Menu scenic orbit (2441–2446): camera orbits at radius 26/14 around (0,15.5,58) when menu open.

### 3.3 Renderer

- Context (1105–1110): `webgl2 {antialias:true, alpha:false, powerPreference:'high-performance'}` → fallback `webgl`. `isWebGL2` check; `OES_element_index_uint` for WebGL1.
- Shaders: 8 programs (lines 1127–1476): sky dome (Snell's window), world (caustics + fog + point lights), flora (kelp sway), god rays, fish, manta, jellyfish, particles.
- Uniforms: `uVP`, `uCamPos`, `uTime`, `uSunDir`, `uHighlightPos/Strength`, `uInvVP`, `uPixelRatio`. All fetched per-frame via `gl.getUniformLocation` (lines 2526–2608) — **no cached locations** (perf smell).
- Attributes: `aPos/aNorm/aCol/aMat` (world), `aPos/aCol/aInfo` (flora), etc. Bound each draw via `bindAttr` (2415–2421).
- Draw loop (2522–2610): sky → world (indexed) → flora → fish → manta → jelly → rays (additive) → particles → beacons/radar. No frustum culling, no instancing, no LOD.
- Blending: rays/particles use `SRC_ALPHA/ONE` or `ONE_MINUS_SRC_ALPHA` (2580, 2601); depth mask toggled.
- Depth: near 0.35, far 290 (line 2517). `gl.depthMask` toggled for transparent passes.
- Resolution/DPR (2404–2411): `maxDpr` 0.85/1.35/2.0 by quality; `canvas.width = innerWidth*dpr`. No resize observer beyond `window.resize`.
- Post FX: **none** — tonemapping is in-shader (`finalCol/(finalCol+0.75)`, line 2669) and vignette is CSS. No bloom.

### 3.4 Geometry

Builders (lines 744–1100):
- `addTri` (749–758): flat-shaded triangle, custom normal optional.
- `addQuad` (759–770): flat-shaded quad, single normal per face (no split vertices for hard edges — actually each face gets its own 4 verts via vCount increment, so edges are hard by construction).
- `addBox` (771–792): 8-corner rotated box, 6 quads. **This is the box primitive everything reduces to.**
- `addFrustum` (793–812): open cylinder/cone frustum with optional top cap.
- `addAmalaka` (813–829): ribbed fluted dome (5 steps × ribs×2 segments).
- `addTemplePillar` (830–844): base box + frustum shaft + capital box cross.
- `addShikhara` (845–906): plinth boxes + body box + 20 stacked boxes (tiers) + 8 urushringa box stacks + amalaka + finial. **Straight-sided tiered box stack, no curve.**
- `addKirtiTorana` (908–931): 2 pillars + lintel boxes + 16 rotated boxes forming arch curve.
- `addSunkenShip` (933–970): boxes for keel/ribs/planks/mast.
- `addUrbanHaveli` (972–1021): boxes for walls/eaves/merlons/chhatri dome (frustum pillars + amalaka).
- `addRockArch` (1023–1057): 22-segment tube with 8 sides — **the one genuinely curved primitive** (lathe-like).
- `addStoneAnchor` (1059–1064): 3 stacked boxes.
- `addViaduct` (1066–1084): box piers + box arches.

Segment counts: shikhara tiers 20 (detail 2) / 9 (detail 1); amalaka ribs×2 (8–28); frustum segs 6–16; rock arch 22×8; kelp 6 segs. No LOD runtime selection.

Triangle counts (approx): world mesh single indexed buffer; `vCount` can exceed 65535 (uses Uint32, line 1090). Flora ~ thousands of triangles; fauna ~ 12k fish verts. Total likely 100k–300k triangles. No draw-call batching beyond one buffer per category.

Axis-aligned box structures: shikhara (tiers), pillars (shafts), haveli walls, sea walls, plinths, kunda steps (line 1659–1665, 4 boxes per tier × 5), palace plinth (1600–1601), terrain (104×104 grid, line 1486).

### 3.5 Sonar / HUD / lore / menu / telemetry

- HUD DOM (373–453): `#hud`, top bar with brand + telemetry (`#depthVal`, `#districtVal`, `#coordVal`), controls group (audio/reset/zen/menu buttons), `#districtToast`, `#radarWrap`/`#radarCanvas` (236×236, scaled CSS 118px), `#lorePanel`, `#touchPad`, `.bottom-dock`/`#waypointNav`.
- Beacons (195–227, 2109–2143): DOM divs projected each frame via `M4.project` (2613–2625); click opens lore.
- Waypoints (275–289, 2137–2142): `.wp-btn` per district, click → `travelToDistrict`.
- Lore panel (229–268, 2145–2165): tag/title/depth/era/quote/body/history; `openLore`, `closeLore`.
- Radar (2363–2399): 2D canvas, 3 concentric rings, crosshairs, district pips, swimmer + view cone. Click → teleport.
- Telemetry updated in render loop (2502–2514): depth `(44 - pos.y*0.92)`, district name, coords `xE, -zN`.
- Menu (53–127, 345–369): dive button, controls grid, quality buttons. `openMenu`/`closeMenu` (2186–2200).
- Zen mode (2212–2217): toggles `.zen-hidden` on hud + beacons.
- QA handle (2332–2358): `window.__ABYSSAL__`.

### 3.6 Audio

- `initAudio` (2028–2059): `AudioContext`, `masterGain` gain 0.0001; 3 s looping noise buffer (lowpass 170 Hz, gain 0.42) + 3 sine oscillators (55/82.41/110 Hz, gains 0.09/0.045/0.045) → masterGain → destination.
- `triggerWhaleCall` (2061–2078): triangle oscillator, freq ramp 115–163–83 Hz over 4.2 s, lowpass 280, gain envelope 0.0001→0.055→0.0001.
- `playChime` (2080–2092): 3 sines (392/523.25/659.25) with staggered 0.08 s, gain 0.05, decay 1.3 s; **connects to `audioCtx.destination` directly, bypassing masterGain** (minor bug — chime volume not master-controlled).
- `toggleAudio` (2094–2104): resumes suspended context, flips `state.audioOn`, ramps masterGain to 0.55/0.0001 over 0.35 s.
- Whale calls scheduled in render loop (2434–2436) every 11–21 s.
- Unlock requirement: user click (button or Dive In triggers audio only via button). `AudioContext` created lazily.

### 3.7 Mobile

- Media query `max-width: 900px` (321–336): toast repositioned, waypoint names hidden, radar shrunk to 88px, HUD buttons lose labels, `#touchPad` becomes flex, lore panel becomes bottom sheet, controls grid single column.
- Touch pad (435–447, 2240–2247): 5 buttons (ascend/forward/descend, left/back/right) mapping to keyboard codes via pointer events.
- Look: drag on canvas works on touch (pointer events). No right-stick, no virtual analog stick, no safe-area insets, no orientation lock/preference.
- DPR (2405–2406): quality-capped; mobile default 'med' → 1.35 max dpr.

### 3.8 Error/fallback screen

- `#fallbackError` (315–319, 457–462): hidden by default (`display:none`), shown only if `!gl` (line 1108). Text: "WebGL Context Unavailable / Your browser could not initialize WebGL rendering." Hard-coded to WebGL; no WebGPU mention, no retry, no compatibility-mode path.

---

## 4. Why It Looks "Minecraft"

Numbered root causes, each with evidence:

1. **Dominant primitive is an axis-aligned box.** `addBox` (lines 771–792) is the only solid primitive; `grep addBox(` returns 78 call sites plus builder-internal calls. Every wall, plinth, pillar shaft, shikhara tier, kunda step, sea-wall block is a box. Silhouettes read as stacked crates.
2. **Flat 24-vertex cube normals with no bevel.** `addBox` emits 6 quads each with a single face normal (lines 759–770, 786–791). Edges are infinitely sharp; there is no chamfer, no edge catch, no normal perturbation. Specular (line 1217, exponent 26) is weak and uniform.
3. **Shikhara is a straight-sided box stack.** `addShikhara` tiers loop (lines 870–883): `w = baseW * 0.88 * pow(1 - um*0.78, 0.64)` stacked as boxes of height `spireH/tiers`. No lathe, no spline, no entasis; urushringas are 8 vertical box stacks (885–899). Reads as a ziggurat, not a Nagara curvilinear spire.
4. **Torana arch is boxes, not a curve.** `addKirtiTorana` (908–931) builds the arch from 16 rotated boxes (line 929) with a sine offset; no swept profile, no moulding.
5. **Pillars are box shafts.** `addTemplePillar` (830–844): base box, frustum shaft (8 segs), capital boxes. No fluting, no entasis, no base moulding; the "frustum" shaft is a low-poly cone (8 segments).
6. **Kunda steps are 4 boxes per tier.** Lines 1659–1665: `addBox` × 4 per tier, 5 tiers. No chamfered step nosing, no drainage channels.
7. **Repeated identical blocks.** Boulders (line 1712–1719) are boxes with random rotation; sea-wall blocks (1515–1528) are identical boxes; avenue flagstones (1549–1552) near-identical. No variation in profile.
8. **No normal maps / procedural relief.** The world shader (1194–1272) uses vertex normals only plus `vnoise` grain (line 1197–1198) for albedo variation. No tangent-space normal mapping, no carved relief, no moulding profiles.
9. **Lighting flattens form.** Single directional "sun" (`uSunDir`, line 1179) + hemispherical ambient (1215) + 4 point lights (1230–1242). No contact shadows, no AO beyond per-vertex `ao` (baked into `aMat.y`, line 755), no SSR/SSAO. Caustics (1225–1228) are projected XZ patterns that ignore surface curvature.
10. **Scale/proportion issues.** Storey heights: haveli `h*0.9` floor (981); palace plinth 2 m + 1 m (1600–1601); temple shikhara 25.5 m on a ~23 m base. Column spacing 5.8 m (1610) with 0.84 m shafts — reads as spindly. Wall thickness 0.9 m for multi-storey (981) is thin. No entasis.
11. **No instancing/LOD.** Everything is one giant buffer or per-category buffers (1721, 1830, 1865, 1902, 1933, 1980). The draw loop (2532–2610) draws all buffers every frame with no culling. Detail level (`addShikhara` 9 vs 20 tiers, line 871) is chosen at build time and never adapts to `state.quality` (2006), so "Low" quality still builds 20-tier shikharas (line 1632 calls `addShikhara(..., 2)`).
12. **No post-processing.** No bloom, no depth of field, no color grading beyond in-shader tonemap (line 2669). Underwater murk is a single exponential fog (1258–1259).

---

## 5. Why WebGPU Never Initialises

Proof from the code (every claim cites lines):

- **Only WebGL context creation exists.** Lines 1105–1107:
  ```js
  const gl = canvas.getContext('webgl2', { antialias: true, alpha: false, powerPreference: 'high-performance' })
          || canvas.getContext('webgl', { antialias: true, alpha: false });
  ```
  There is no `navigator.gpu`, no `requestAdapter`, no `requestDevice`.
- **No async adapter/device negotiation.** The init block (1105–1111) is fully synchronous; `return` on failure (1108) renders nothing else.
- **No WGSL.** All shaders are GLSL ES strings passed to `compileShader` (1112–1125) with `gl.VERTEX_SHADER`/`gl.FRAGMENT_SHADER`. No `device.createShaderModule`.
- **No `GPUCanvasContext.configure`.** The canvas is never configured for WebGPU; `getContext('webgpu')` is never called.
- **No feature/limit negotiation.** No `requiredFeatures`, `requiredLimits`, MSAA sample count negotiation, or format selection.
- **Error UI is hard-coded to WebGL.** `#fallbackError` (457–462) reads "WebGL Context Unavailable / Your browser could not initialize WebGL rendering." Shown at line 1108.
- **Shader dialect assumes GLSL.** Varyings/attributes/uniforms (`attribute vec3 aPos`, `varying vec3 vWorldPos`, `uniform mat4 uVP`, `gl_FragColor`, `gl_PointSize`, `gl_PointCoord`) are WebGL-specific; a WebGPU port requires full WGSL rewrite.
- **What happens today on a WebGPU-capable browser:** `getContext('webgl2')` succeeds (all major browsers still ship WebGL2), so the app runs the GLSL pipeline unchanged. WebGPU is never attempted, never advertised, and the fallback screen never appears. The "missing WebGPU" is an absence, not a runtime failure — there is simply no WebGPU code path.

---

## 6. Keep / Replace / Delete

| Subsystem | Verdict | Reason | Migration note |
|---|---|---|---|
| Data model (`DISTRICTS`) | **Keep (remap)** | Rich lore + spawn points; IDs mismatch brief | Remap to canonical IDs/centres (brief §3); carry quote/body/history verbatim |
| Lore copy & panel CSS | **Keep** | Best UI asset; cinematic glass/gold | Carry `#lorePanel` CSS (229–268) and DOM (414–433) as-is |
| Menu + controls grid | **Keep** | Good UX, quality selector | Carry CSS 53–127, DOM 345–369; add touch help |
| HUD top bar / telemetry | **Keep** | Clean, compact | Carry 129–166; add collapsing behaviour |
| Sonar radar | **Keep (rewrite draw)** | Concept excellent | Reimplement `drawRadar` (2363–2399) on canvas or WebGPU UI; keep 300 m scale |
| Beacons overlay | **Keep** | Good navigation affordance | Keep DOM 195–227 + projection logic 2613–2625 |
| Camera math | **Replace** | No wall collision, no walk mode, no mobile | Keep yaw/pitch + damping; add collision layer + analog input |
| Input layer | **Replace** | Desktop-centric; touch pad is button grid | Unify per brief §4; add virtual sticks |
| Audio graph | **Keep** | Solid procedural design | Carry 2027–2104; fix chime→masterGain bug (2090); keep gesture unlock |
| Renderer (WebGL/GLSL) | **Delete/Replace** | No WebGPU, no post FX, no MSAA explicit | Full WebGPU+WGSL rebuild; keep pass ordering |
| Geometry (box stacks) | **Delete/Replace** | Root cause of blocky look | Implement lathe/loft/bevel per doc 03 |
| Effects (caustics/fog) | **Replace** | Caustics ignore normals; single fog | Keep colour palette; upgrade to normal-aware |
| Fallback screen | **Replace** | Hard-coded WebGL text | WebGPU-first with WebGL2 compat mode (brief §1) |
| Mobile handling | **Replace** | CSS-only, no sticks/safe-area | Rebuild per brief §4 mobile |
| Terrain | **Keep (refine)** | Good fbm + district plateaus | Keep `terrainHeight` (696–739); add higher-res + LOD |

---

## 7. Rebuild Risks and Constraints

- **Single-file size:** source is 129.6 KB / 2,635 lines; rebuild will be larger (WGSL strings). Keep under ~400 KB; split into clearly delimited sections.
- **WGSL validation traps:** explicit bind group layouts, storage buffer alignment (16-byte), MSAA sample counts, depth format precision (`depth24plus` vs `depth32float`), `@builtin(position)` clip-space Z [0,1] (vs GL [-1,1]) — projection math must change (line 630 NDC).
- **Mobile GPU limits:** tile-based deferred renderers (Adreno/Mali) dislike overdraw from transparent god rays (2580) and 1,000 point particles (2609). Budget transparent passes.
- **Portrait layout:** current media query (321–336) only shrinks; rebuild must reposition controls for portrait with safe-area insets.
- **Pointer lock:** only after user gesture (line 2222 already does this); never trap touch users. Keep fallback drag-look.
- **Audio autoplay:** `AudioContext` suspended until resume (2097); keep gesture gating. iOS requires unlock on first tap.
- **Depth precision:** near 0.35 / far 290 (2517) with 24-bit depth may z-fight on steps. Use `depth32float` or reverse-Z.
- **Transparent overdraw:** god rays additive (2580) + jellyfish (2591) + particles (2601) = 3 transparent passes; sort back-to-front or use OIT.
- **MSAA cost:** brief wants MSAA; 4× MSAA on mobile is expensive. Consider 2× or FXAA.
- **Procedural texture generation:** normal maps generated on CPU must be budgeted; avoid per-frame allocation (brief §1 performance).
- **WebGPU availability:** Safari/iOS WebGPU is recent; WebGL2 compat mode must render the **same meshes** (brief §1 fallback). Keep mesh data API-agnostic (plain typed arrays) so both paths consume it.
- **Testing matrix:** desktop Chrome/Edge/Firefox/Safari + mobile iOS/Android; pointer lock, touch, audio unlock, fallback.

---

## 8. Acceptance Criteria for the Rebuilt App

Measurable, derived from problems found:

1. `navigator.gpu` adapter + device acquired with **zero** validation errors in console on Chrome/Edge (no `GPUValidationError`).
2. WebGPU path renders all 6 canonical districts (brief §3) with procedural meshes; no axis-aligned box silhouettes visible in skyline (visual QA).
3. Sustains 60 fps on mid-range desktop GPU and ≥30 fps on modern mobile (no per-frame allocations in render loop — buffers reused).
4. Draw calls ≤ 60/frame desktop, ≤ 40/frame mobile; triangles ≤ 500k desktop / 200k mobile.
5. No z-fighting on stepped surfaces (kunda steps, palace stairs) at default camera; depth precision verified.
6. Control parity: all brief §4 desktop + mobile controls functional; pointer lock only after gesture; touch users never trapped.
7. District fast-travel keys 1–6 map to canonical districts in order; HUD bar, sonar pips, mobile sheet share order.
8. Fallback: on a browser without WebGPU, WebGL2 compat mode renders the **same procedural meshes** with simplified shading; never blank, never placeholder boxes.
9. Audio unlocks on first user gesture; ambient + whale calls + chimes audible; no console errors.
10. Mobile: virtual sticks (left move, right look) + ascend/descend buttons + boost + district sheet; safe-area insets respected; portrait + landscape usable.
11. Reduced-motion option disables head bob + strong caustic motion.
12. Single file ≤ 400 KB; no external asset downloads.

---

## 9. Recommended Module Map (single-file rebuild)

Ordered sections/functions the main agent should implement:

1. **Constants & District Registry** — canonical 6 districts (brief §3) with id/name/centre/spawn/colour/lore; remap source copy.
2. **Math & Noise** — V3, M4 (clip-space Z [0,1] for WebGPU), invertMat4, fbm2, terrainHeight (refined).
3. **Mesh Builder API** — `MeshBuilder` with `addVertex`/`addTriangle`, plus profile/lathe/loft/bevel helpers (doc 03). Output plain typed arrays consumable by both WebGPU and WebGL2.
4. **Procedural Geometry Library** — `buildColumn`, `buildShikhara`, `buildGopura`, `buildTorana`, `buildHaveli`, `buildRockArch`, `buildTerrain`, `buildKelp`, etc. No box stacks for silhouettes.
5. **World Assembly** — district builders placing geometry; instanced batches for repeated props (boulders, anchors, pillars).
6. **Material System** — material IDs + procedural stone/gold/coral/teal; normal/roughness packed.
7. **Renderer Core (WebGPU)** — adapter/device, canvas config, depth+MSAA, bind groups, pipelines, draw loop, frustum culling, LOD.
8. **Renderer Fallback (WebGL2)** — same mesh data, simplified shaders.
9. **Post FX** — HDR bloom, tonemap, caustics composite.
10. **Camera & Physics** — yaw/pitch, movement, collision (floor + walls), fast-travel, walk mode (optional).
11. **Input** — unified action layer, desktop + touch, virtual sticks.
12. **Audio** — Web Audio graph, gesture unlock.
13. **UI / HUD / Sonar / Lore / Menu** — carry CSS/DOM from source; add mobile sheet.
14. **Bootstrap** — init, resize, render loop, `window.__ABYSSAL__`, reduced-motion.

---

## 10. Appendix A — District Lore (Verbatim, lines 471–580)

Each entry quoted for migration fidelity.

**harbor (line 472–489):** tag "District I · Historical Inspiration"; era "Outer Sea-Wall & Jetty"; quote (486): "Beside the basalt bastions and three-holed stone anchors rests the ribbed hull of a spice-ship that never cleared the reef." body (487): "The southern sea-gate opens onto Swarna-Dwaraka’s fortified outer harbor. Swim past semicircular basalt jetties, mooring bollards, and massive triangular stone anchors to inspect a tilted ancient wooden trade galley whose broken masts and exposed hull ribs shelter schooling fish." history (488): "Inspired by real marine archaeology off Dwarka, Gujarat (S.R. Rao, ASI & NIO): submerged semicircular/rectangular stone jetty blocks and triangular composite stone anchors carved of basalt, sandstone, and limestone."

**bazaar (490–507):** tag "District II · Mythological City"; era "Merchant Colonnades & Havelis"; quote (504): "Along these colonnaded lanes, pearl-divers and astronomers once traded beneath carved sandstone awnings." body (505): "West of the ceremonial boulevard stretches an entire submerged urban quarter of multi-story stone courtyard residences (havelis), arched bazaar stalls, fallen fluted lintels, and a central octagonal market well now reclaimed by swaying emerald kelp." history (506): "While ancient Sanskrit epics describe Dwaraka as a vast planned coastal city with broad avenues, markets, and residential quarters, this submerged urban district is an original architectural reimagining."

**palace (508–525):** tag "District III · Mythological Citadel"; era "Terraced Sabha & Throne Court"; quote (522): "Broad stepped terraces rise toward the pillared Sabha hall where the sea-kings once convened beneath gilded ceilings." body (523): "Occupying the eastern plateau, the Rajmahal is a monumental secular palace complex featuring multi-tiered stone plinths, twin pillared audience halls, cantilevered stone balconies, an arched royal viaduct, and an illuminated sunken throne pavilion." history (524): "Blends classical West Indian royal pavilion proportions (Sabha-Mandapas, stepped plinths, and carved brackets) into a sprawling explorable palace precinct."

**temple (526–543):** tag "District IV · Central Sanctum"; era "Grand Shikhara & Kirti-Torana"; quote (540): "When the ocean rose over the golden spires, the central sanctum did not perish—it became a lantern for the abyss." body (541): "At the heart of the sunken capital stands the towering 20-tier curvilinear Great Shikhara ringed by nested urushringa turrets, fronted by the pillared Ranga-Mandapa and framed by the monumental Kirti-Torana victory gateway." history (542): "Draws directly on West Indian Maru-Gurjara / Nagara temple geometry—curvilinear rekha-prasada shikharas, fluted amalakas, and freestanding kirti-torana arches."

**kunda (544–561):** tag "District V · Sacred Reservoir"; era "Geometric Stepped Basin"; quote (558): "Pyramidal stairs descend into a luminous spring where bioluminescent lotuses bloom in eternal twilight." body (559): "Carved deep into the western sacred terrace, concentric geometric stone staircases descend toward a glowing aquamarine crystal basin flanked by four corner shrine pavilions and lush coral-draped ledges." history (560): "Inspired by Gujarat’s stepped temple reservoirs (such as the Surya Kund at Modhera and Rani ki Vav), reimagined as a deep-sea sanctuary."

**grotto (562–579):** tag "District VI · Bioluminescent Wilds"; era "Kelp Forests & Natural Sea-Arches"; quote (576): "Beyond the northern sea-wall, ancient stone surrenders completely to towering kelp cathedrals, violet corals, and gliding mantas." body (577): "Where the ruined northern observatory meets the deep canyon, natural carved rock arches frame a dreamy abyssal garden: dense swaying kelp forests sparkling with golden motes, glowing magenta-violet coral beds, barrel sponges, and giant manta rays circling overhead." history (578): "An environmental tribute to deep-ocean bioluminescent ecosystems and the Abyssal Garden aesthetic—contrasting untamed marine wilderness with Dwaraka’s sunken masonry."

## 11. Appendix B — Shader Uniform/Attribute Inventory

| Program | Lines | Vertex attrs | Key uniforms | Purpose |
|---|---|---|---|---|
| progSky | 1127–1165 | aPos (vec2) | uInvVP, uCamPos, uTime, uSunDir | Sky dome + Snell's window shimmer |
| progWorld | 1167–1273 | aPos/aNorm/aCol/aMat (vec3,vec3,vec3,vec2) | uVP, uCamPos, uTime, uSunDir, uHighlightPos/Strength | Stone world + caustics + fog + point lights |
| progFlora | 1275–1302 | aPos/aCol/aInfo (vec3,vec3,vec2) | uVP, uTime, uCamPos | Kelp sway + bioluminescent motes |
| progRay | 1304–1324 | aPos/aUv/aPhase (vec3,vec2,float) | uVP, uTime, uCamPos | Volumetric god rays (additive) |
| progFish | 1326–1357 | aPos/aCenter/aParams (vec3,vec3,vec4) | uVP, uTime | 280 fish schools |
| progManta | 1359–1390 | aPos/aCenter/aParams (vec3,vec3,vec4) | uVP, uTime | 6 manta rays |
| progJelly | 1392–1437 | aPos/aCenter/aParams (vec3,vec3,vec3) | uVP, uTime, uCamPos | 24 jellyfish (transparent) |
| progPart | 1439–1476 | aPos/aInfo (vec3,vec3) | uVP, uCamPos, uTime, uPixelRatio | 1000 marine snow/bubbles (points) |

`aMat` packing: x = matType (0..6 float), y = AO (0.35..1.0). Material branches in fragment shader: 1204 (`<0.5` terrain), 1200 (`0.5–3.5` stone), 1244 (`3.5–4.5` gold/emissive), 1246 (`4.5–5.5` cyan), 1248 (`≥5.5` violet).

## 12. Appendix C — Geometry Counts & Segments

- Terrain grid: 104×104 cells (line 1486), 10,816 quads ≈ 21,632 tris.
- Fish: 6 shoals × (50+45+45+55+35+50) = 280 fish × 46 template verts ≈ 12,880 tris.
- Mantas: 6 × 18 template verts ≈ 108 tris.
- Jellyfish: 24 × (14×5×6 + 4×4×6 + 7×5×6) ≈ 24 × 738 ≈ 17,712 tris.
- Particles: 1,000 points.
- World mesh: single indexed buffer; `useUint32` when vCount > 65535 (line 1090). Estimated 50k–150k tris. No LOD.
- Shikhara tiers: 20 (detail 2) / 9 (detail 1) (line 871); urushringas 8 stacks (line 885). Amalaka ribs×2 (8–28 segs) (814).
- Rock arch: 22 segments × 8 sides (1027).
- Kelp: 6 segments per strand, 2–3 blades, 9 zones (1797).

## 13. Appendix D — Mobile & Viewport Details

- Viewport meta: `width=device-width, initial-scale=1.0` (line 5) — no `viewport-fit=cover`, no max-scale.
- Media query breakpoint: 900px (321). Below: touchPad shown (329), radar 88px (326), waypoint names hidden (323), HUD button labels hidden (328), lore panel becomes bottom sheet (331–335), controls grid single column (330).
- Touch pad buttons (435–447): ascend/forward/descend + left/back/right, each maps to keyboard code via pointer events (2240–2247).
- No safe-area insets, no orientation handling, no virtual analog sticks, no right-half look zone beyond canvas drag.
- DPR cap by quality: low 0.85, med 1.35, high 2.0 (2405); mobile default med.

## 14. Appendix E — Audio Graph Detail

- Context: `AudioContext`/`webkitAudioContext` (2030); masterGain 0.0001→0.55 (2034, 2101).
- Ambient: 3 s looping noise buffer (sampleRate×3, lowpass 170 Hz, gain 0.42) + 3 sine oscillators (55/82.41/110 Hz, gains 0.09/0.045/0.045) → masterGain (2037–2057).
- Whale call: triangle osc, freq 115→×1.42→×0.72 over 4.2 s, lowpass 280, gain 0.0001→0.055→0.0001 (2061–2078). Scheduled every 11–21 s in render loop (2434–2436).
- Chime: 3 sines (392/523.25/659.25), staggered 0.08 s, gain 0.05, decay 1.3 s — **connects to `audioCtx.destination` directly (line 2090), bypassing masterGain** (bug: not muted when audio off).
- Unlock: button click → `toggleAudio` → resume suspended context (2097). Dive In does not start audio.

## 15. Appendix F — Key Code Excerpts

Camera forward vector (2461–2462):
```js
const fwd = [-Math.sin(state.yaw)*Math.cos(state.pitch), Math.sin(state.pitch), -Math.cos(state.yaw)*Math.cos(state.pitch)];
const right = [Math.cos(state.yaw), 0, -Math.sin(state.yaw)];
```

Floor collision (2491–2493):
```js
const floorY = terrainHeight(state.pos[0], state.pos[2]) + 2.0;
if (state.pos[1] < floorY) { state.pos[1] = floorY; if (state.vel[1] < 0) state.vel[1] = 0; }
if (state.pos[1] > 36.0) { state.pos[1] = 36.0; if (state.vel[1] > 0) state.vel[1] = 0; }
```

WebGL init (1105–1110):
```js
const gl = canvas.getContext('webgl2', { antialias: true, alpha: false, powerPreference: 'high-performance' })
        || canvas.getContext('webgl', { antialias: true, alpha: false });
if (!gl) { document.getElementById('fallbackError').style.display = 'flex'; return; }
```

Shikhara tier loop (870–883):
```js
const tiers = detailLevel >= 2 ? 20 : 9;
for (let t = 0; t < tiers; t++) {
  const um = (t + 0.5) / tiers;
  const w = baseW * 0.88 * Math.pow(1.0 - um * 0.78, 0.64);
  const th = spireH / tiers, ty = spireY + um * spireH;
  this.addBox(cx, ty, cz, w*sr, th*0.94, w*sr, col, 2, 0, 0, ao);
  ...
}
```

Fog (1258–1259):
```glsl
float dist = length(uCamPos - vWorldPos);
float fogAmt = clamp(1.0 - exp(-dist * 0.0108), 0.0, 0.97);
```

Tonemap (2669–2670):
```glsl
finalCol = finalCol / (finalCol + vec3(0.75));
finalCol = pow(finalCol, vec3(0.92));
```

## 16. Appendix G — Builder Function Signatures (lines 749–1084)

- `addTri(a, b, c, color, matType, aoA=1, aoB=1, aoC=1, customNorm=null)` (749) — flat triangle; optional custom normal.
- `addQuad(a, b, c, d, color, matType, aoBot=0.85, aoTop=1.0)` (759) — flat quad, single normal.
- `addBox(cx, cy, cz, sx, sy, sz, color, matType=1, rotY=0, rotZ=0, aoBase=0.70, rotX=0)` (771) — 8-corner rotated box, 6 quads.
- `addFrustum(cx, y0, cz, r0, r1, h, segs, color, matType=1, ao0=0.72, ao1=1.0, phase=0)` (793) — open cylinder/cone frustum, optional top cap.
- `addAmalaka(cx, y0, cz, radius, height, ribs, color, matType=2)` (813) — ribbed fluted dome, 5 steps × ribs×2 segments.
- `addTemplePillar(cx, y0, cz, totalH, scale=1.0, broken=false, color=[0.48,0.45,0.39])` (830) — base box + frustum shaft (8 segs) + capital cross.
- `addShikhara(cx, y0, cz, baseW, totalH, detailLevel=2)` (845) — plinth boxes + body box + tiers + urushringas + amalaka + finial.
- `addKirtiTorana(cx, y0, cz, span, height, rotY=0)` (908) — 2 pillars + lintel boxes + 16 rotated boxes (arch).
- `addSunkenShip(cx, y0, cz, rotY=0.55)` (933) — keel/ribs/planks/mast boxes.
- `addUrbanHaveli(cx, y0, cz, w, d, h, rotY=0, ruined=false)` (972) — walls/eaves/merlons/chhatri dome (frustum pillars + amalaka).
- `addRockArch(cx, y0, cz, span, height, rotY=0)` (1023) — 22-segment × 8-side tube (the one curved primitive).
- `addStoneAnchor(cx, y0, cz, scale=1.0, rotY=0, tiltZ=0.25)` (1059) — 3 stacked boxes.
- `addViaduct(x0, z0, dx, dz, arches, spanW, height, brokenIndex=-1)` (1066) — box piers + box arches.
- `build(gl)` (1086) — uploads to GL buffers; returns `{posBuf,normBuf,colBuf,matBuf,idxBuf,count,useUint32}`.

## 17. Appendix H — World Construction Sections (lines 1478–1721)

- A. Terrain 300×300 (104 grid) (1484–1509).
- B. District I Harbor: sea-wall breakwaters (1515–1528), semicircular jetty (1529–1534), 7 stone anchors (1535–1539), sunken ship (1540–1542).
- C. Royal Boulevard: 2 kirti-toranas (1546–1547), flagstone causeway (1549–1552), guardian stambhas/avenue pillars (1554–1568).
- D. District II Bazaar: 6 havelis (1573–1583), octagonal fountain/well (1584–1588), E-W avenue (1589–1593).
- E. District III Palace: two-tier plinth (1600–1601), grand staircase (1603–1605), 20-pillar sabha (1607–1613), roofed wings (1615–1617), 4 corner shikharas (1619–1621), throne pavilion (1623–1624), viaduct (1626).
- F. District IV Temple: main shikhara 25.5 m (1632), 4 panchayatana shrines (1634–1637), ranga-mandapa (1640–1653).
- G. District V Kunda: 5 tiers × 4 boxes (1659–1665), 4 corner shikharas (1666–1668), crystal basin (1669), viaduct (1671).
- H. District VI Grotto: 3 rock arches (1677–1679), 7 barrel sponges (1682–1692), northern observatory ring (1694–1704).
- I. Distant skyline: 7 shikharas (1707–1709); 130 scattered boulders (1712–1719).

## 18. Appendix I — Event Wiring (lines 2219–2358)

- `btnDiveIn` click → closeMenu + requestPointerLock (2219–2223).
- `btnMenu` → openMenu; `loreClose` → closeLore; `btnReset` → resetSwimmer; `btnAudio` → toggleAudio; `btnZen`/`zenRestore` → toggleZen (2224–2229).
- `.q-btn` click → set quality + resize (2231–2237).
- `.pad-btn` pointer events → keys add/delete (2240–2247).
- Canvas pointerdown/move/up → drag-look or pointer-lock look (2259–2279).
- `dblclick` → requestPointerLock (2255–2258).
- `pointerlockchange` → toggle `.locked` class (2251–2253).
- `wheel` → velocity push along view (2283–2292).
- `keydown`/`keyup`: Esc menu/lore toggle, R reset, H zen, M audio, 1–6 travel, movement codes (2294–2314).
- `radarCanvas` click → teleport (2317–2330).
- `window.resize` → resize (2412).
- `window.__ABYSSAL__` exposed (2332–2358): diveIn, travelTo, getState.

## 19. Appendix J — CSS Design Tokens (lines 8–21)

`:root` defines 19 tokens: `--bg #020b14`, `--glass`, `--glass-strong`, `--border`, `--border-gold`, `--text #eaf6f8`, `--muted #8cb8c5`, `--gold #e6c076`, `--cyan #66e8e8`, `--magenta #d46cff`, `--serif "Palatino Linotype", "Book Antiqua", Palatino, Georgia, serif`, `--sans` system stack. Carry all tokens forward; they define the cinematic palette.

## 20. Appendix K — Camera & Physics Constants

- Explorable bounds: X/Z ±118 (2489–2490).
- Floor clearance: terrainHeight + 2.0 (2491).
- Ceiling: 36.0 (2493).
- Boost accel: 42.0; normal: 22.0 (2464).
- Drag: exp(-dt*3.2) (2482).
- Pitch clamp: ±1.15 rad (2269, 2275).
- Yaw/pitch damping: dt*10.0 (2457–2458).
- Fast-travel speed: dt*0.85 (≈1.18 s, 2448).
- FOV: 56° (2517); near 0.35, far 290.0 (2517).
- Depth formula: (44.0 - pos.y*0.92) metres (2512).

## 21. Appendix L — DOM ID Inventory (lines 341–462)

Canvas/UI: `glCanvas` (341), `reticle` (343), `startMenu` (346), `beaconsLayer` (371), `hud` (373), `districtToast` (407), `radarWrap`/`radarCanvas` (409–410), `lorePanel` + children `loreTag`/`loreTitle`/`loreDepth`/`loreEra`/`loreQuote`/`loreBody`/`loreHistory`/`loreClose` (414–432), `touchPad` (436), `waypointNav` (450), `zenRestore` (455), `fallbackError` (457).

HUD controls: `btnAudio`/`audioWave` (388–389), `btnReset` (392), `btnZen` (396), `btnMenu` (400), `btnDiveIn` (351). Telemetry: `depthVal` (379), `districtVal` (381), `coordVal` (383).

## 22. Appendix M — CSS Block Inventory (line ranges)

- `:root` tokens (8–21); reset (23–29); canvas/vignette/reticle (31–51).
- Start menu (53–127); HUD (129–166); district toast (167–176); radar (178–193); beacons (195–227); lore panel (229–268); bottom dock (270–293); touch pad (295–307); zen restore (309–313); fallback error (315–319); mobile media query (321–336).

## 23. Appendix N — Performance Observations

- `gl.getUniformLocation` called per draw per frame (2526–2608) instead of cached — ~30+ lookups/frame.
- `bindAttr` re-binds all buffers each pass (2415–2421) — VAOs not used; WebGL2 supports VAOs.
- No frustum culling: all buffers drawn every frame (2532–2610) including distant skyline shikharas (1707).
- No instancing: 130 boulders (1712–1719) are individual boxes in the world buffer (merged, so OK), but fish/mantas/jellies use per-vertex center/params expansion (1897–1899, 1929–1931, 1958–1978) — large buffers.
- `invertMat4` (639–662) runs every frame (2520) for sky dome — 16×16 inverse on CPU.
- `M4.project` runs for every beacon every frame (2614–2625) — 6 projections.
- `drawRadar` (2363–2399) runs every frame when HUD visible (2626) — 2D canvas redraw.
- `terrainHeight` (696–739) uses fbm2 with 4-octave noise — called during build (1489–1492) and at runtime for collision (2491) and radar teleport (2324) — fine, but not cached.

## 24. Appendix O — Known Bugs / Smells in Source

1. Chime connects to `audioCtx.destination` directly (2090), bypassing masterGain — plays even when audio "off".
2. `state.keys` stores both `'Space'` (touch pad, 2241) and `'KeyW'` etc.; keyboard handler uses e.code (`'Space'`, `'KeyW'`) — consistent, but touch pad data-key for forward is `'KeyW'` while label is W — OK.
3. `quality` low/med/high only affects DPR (2405); `addShikhara` detailLevel (871) never adapts — Low quality still builds 20-tier shikharas (1632 calls level 2).
4. `resetSwimmer` hard-codes harbor spawn (2205) — no per-district reset.
5. `travelToDistrict` with showLorePanel=false shows toast (2183) but `startTravel` still runs — OK.
6. `renderPos`/`renderYaw` reassigned in menu branch (2441–2446) but `eye` uses renderPos (2498) — OK.
7. `depthEl` formula (2512) `(44.0 - pos.y*0.92)` gives ~28 m at spawn y=11.5 — matches harbor depth 29.4 m.
8. No `devicePixelRatio` cap on mobile beyond quality; default med 1.35.
9. `OES_element_index_uint` fallback (1110) for WebGL1 never tested path; WebGL1 lacks many features used (VAOs not used, but MRT no).

## 25. Appendix P — Coordinate Frame Verification

Source frame: +X east, +Z south, Y up (lines 2461–2462 fwd/right). Matches brief §2. District centres in source (pos) range x -56..52, z -72..76 ≈ 128 m spread — smaller than brief's 520×440 m city. Rebuild must scale coordinates to brief's canonical centres (citadel 0,-150 etc.) while preserving relative layout. Terrain `terrainHeight` (696–739) covers ±150 m — close to brief's footprint; scale up by ~2×.

## 26. Appendix Q — Canonical District Remapping (source → brief)

| Source id | Source centre (x,z) | Brief canonical id | Brief centre (x,z) | Scale factor |
|---|---|---|---|---|
| harbor | (14, 76) | harbor | (0, 230) | ~2.5× |
| bazaar | (-42, 28) | guilds | (-35, 45) | ~1.2× |
| palace | (52, 6) | citadel | (0, -150) | ~2×, rotate |
| temple | (0, -28) | temple | (155, -105) | ~2× |
| kunda | (-46, -22) | ghats | (-175, 15) | ~3× |
| grotto | (-56, -72) | residential | (150, 75) | ~3×, relocate |

Lore copy (quote/body/history) transfers verbatim; geometry must be rebuilt to brief proportions.

## 27. Appendix R — World Shader Lighting Detail (lines 1194–1272)

- Base colour: `vCol * (0.84 + 0.32*grain)` (1198), grain = two-octave vnoise.
- Stone (matType 0.5–3.5): vertical banding `0.92 + 0.08*sin(y*6.2)` + moss overlay (1201–1203).
- Terrain (matType <0.5): ripple `sin(x*1.5 + z*0.95 + grain*1.5)*0.055` + violet bioluminescent cover near grotto (1204–1211).
- Lambert: `ndotl = max(dot(N,L),0)` (1213); hemispherical ambient mix (0.02,0.07,0.11)→(0.06,0.22,0.29) by N.y (1215).
- Specular: Blinn-Phong, exponent 26, strength 0.22 (stone) / 0.09 (other) (1217).
- Fresnel rim: (1-N·V)^2.8 × 0.48 (1222–1223).
- Caustics: projected XZ, `pow(clamp(1-abs(c1+c2)*0.55,0,1),4)` (1192), applied with `cMask = smoothstep(-0.15,0.65,dot(N,L))*depthFactor` (1226).
- Point lights: 4 (shikhara amber, palace gold, kunda aqua, grotto violet) with inverse-square falloff (1230–1242).
- Emissive materials: matType 3.5–4.5 gold pulse, 4.5–5.5 cyan pulse, ≥5.5 violet pulse (1244–1250).
- Highlight: hovered/selected district radial boost (1252–1255).
- Fog: exponential `1-exp(-dist*0.0108)`, fog colour mixes by height + sun scatter + violet grotto tint (1257–1267).
- Tonemap: `finalCol/(finalCol+0.75)` then `pow(0.92)` (1269–1270).

## 28. Appendix S — Additional Acceptance Details

- WebGPU: `device.lost` handled; adapter fallback to WebGL2 compat mode without blank screen.
- Depth format: `depth24plus` minimum; prefer `depth32float` for step surfaces.
- MSAA: 4× on desktop, 2× or off on mobile (tile-based GPUs).
- No `gl.POINTS`-style 1 px particles in WebGPU (point size not native) — rebuild particles as small quads or use `point-list` with `PointSize` builtin? WGSL vertex can set `@builtin(point_size)` only if feature enabled; safer: instanced quads.
- Audio: `AudioContext.state` must reach 'running' after first gesture on iOS Safari.
- Reduced motion: `prefers-reduced-motion` media query disables head bob (sin time*1.1, 2498) and caustic animation.

## 29. Appendix T — CSS Class Inventory (selected)

`.menu-card`, `.menu-eyebrow`, `.menu-title`, `.menu-sub`, `.dive-btn`, `.controls-grid`, `.ctrl-row`, `.kbd`, `.quality-row`, `.q-btn`, `.top-bar`, `.brand-mark`, `.brand-title`, `.telemetry`, `.dot-live`, `.val-gold`, `.controls-group`, `.hud-btn`, `.districtToast`, `.radarWrap`, `.radarCanvas`, `.radar-caption`, `.beaconsLayer`, `.beacon`, `.beacon-ring`, `.beacon-label`, `.lorePanel`, `.lore-head`, `.lore-tag`, `.lore-title`, `.lore-close`, `.lore-meta`, `.lore-quote`, `.lore-body`, `.lore-history`, `.bottom-dock`, `.waypoints`, `.wp-btn`, `.swim-hint`, `.touchPad`, `.pad-row`, `.pad-btn`, `.zenRestore`, `.fallbackError`, `.vignette`, `.reticle`. Media query at 900 px.

## 30. Appendix U — Terrain Height Formula (lines 696–739)

Base: `(fbm2(x*0.025+4.1, z*0.025-2.3)-0.48)*11.5` + `sin(x*0.36+z*0.24)*0.18`.
District plateaus (smoothstep blend): temple plateau at (0,-28) → 0.6 (699–702); avenue x≈0, z -34..92 → -0.2 (705–708); harbor at (8,78) → -1.2 (711–712); bazaar at (-42,28) → 0.1 (715–716); palace at (52,6) → 2.2 (719–720); kunda at (-46,-22) → -3.2 (723–724); grotto at (-58,-72) → -3.8 (727–728); rim r>105 → +14..+32 (731–732); NE trench z<-85,x>10 → -9.5 (735–737). Rebuild should scale these to brief's larger footprint (~×2) and add higher resolution (current 104 grid over 300 m = 2.9 m/cell).

## 31. Appendix V — Math Helper Inventory (lines 585–694)

- `V3`: sub, add, scale, dot, cross, len, norm, lerp (585–594).
- `M4`: perspective, lookAt, mul, project (596–637). Note `project` uses GL clip-space (cw check 0.1, ndcZ [-1,1]).
- `invertMat4` (639–662) — 4×4 inverse.
- `mulberry32` (664–672) — seeded PRNG.
- `hash2`/`noise2`/`fbm2` (674–689) — 2D value noise, 4 octaves.
- `smoothstep` (690–693).

## 32. Appendix W — Quality / DPR Handling (lines 2006, 2404–2411)

- `state.quality` default 'med' (2006); menu buttons set 'low'/'med'/'high' (2231–2237).
- `resize()` (2404–2411): maxDpr = 0.85 (low) / 1.35 (med) / 2.0 (high); dpr = min(devicePixelRatio, maxDpr); canvas.width/height = innerWidth/Height × dpr.
- No geometry LOD; no shadow map resolution change; quality is purely resolution.

## 33. Appendix X — Sonar Radar Detail (lines 2363–2399)

- Canvas 236×236 backing, CSS 118×118 (183–184, 326).
- 3 concentric rings at 0.33/0.66/1.0 of R (2369); crosshairs (2373–2376).
- District pips: 4.5 px radius, coloured by `d.color` (2382–2384); scale R/118 (2379) — so 1 world unit = 1 px at 118 m radius.
- Swimmer: white 4.2 px dot + view cone (26 px radius, ±0.45 rad) (2386–2398).
- Click: maps to world XZ ±125 (2322–2323), floor height +8.5 min 9.0 (2324).

## 34. Appendix Y — Beacon Projection (lines 2612–2625)

- For each beacon: `M4.project(d.beaconPos, vp, cssW, cssH)` (2615).
- If visible and not menu: display flex, position at p.x/p.y, opacity `max(0.22, min(1, 1.25 - dist/150))` where dist = distance from eye to beaconPos (2620–2621).
- Click on beacon → `openLore(d, true)` (2133) → starts travel.

## 35. Appendix Z — Flora Generation (lines 1723–1833)

- `addKelpStrand(x,y,z,h,segs,phase,colBase,colTip,width=0.22)` (1727) — curved central stalk + alternating side blades.
- `addSeaLotus(cx,cy,cz,scale,palette,phase)` (1759) — 8 petals, inner/outer colour by palette (gold/violet/cyan).
- `addCoralFan(cx,cy,cz,scale,cBase,cTip,phase)` (1774) — 5 branches with lean.
- 9 flora zones (1786–1797): grotto 130 plants radius 26; others 38–60 plants.
- Distribution: kelpRatio tall kelp, +0.32 lotus, rest coral fan (1806–1822).
- Flora buffer: pos/col/info (1826–1832); info.x = sway amount (t0 or 0.35/0.75), info.y = phase.

## 36. Appendix AA — Fauna Generation (lines 1871–1994)

- Fish template: 46 vertices forming a small mesh (body + tail + dorsal) (1874–1885).
- 6 shoals (1886–1891): harbor 50, bazaar 45, palace 45, temple 55, kunda 35, grotto 50 = 280 fish.
- Per fish: center (cx,cy,cz) with ±3 jitter, radius sh.r±4, speed sh.speed×(0.88–1.12), phase random, scale 0.24–0.46 (1894–1896).
- Manta template: 18 verts (wings + head fins + tail) (1909–1920); 6 mantas with radius 24–36, speed ±0.065–0.09 (1921–1927).
- Jellyfish: 24 spots (1940–1947); each has 5-ring bell (14 segs) + 4 oral arms (4 segments) + 7 tentacles (5 segments) (1948–1979). Params: sc, phase, part (0 bell, 1 tentacle, 2 arm).
- Particles: 1000 (240 bubbles + 760 snow), wrapped into 90×42×90 volume around camera (1445–1457).

## 37. Appendix AB — Render Pass Order (lines 2522–2610)

1. Sky dome (depth off, blend off) (2522–2530).
2. World mesh (depth on, depthMask true) (2532–2547).
3. Flora (2549–2557).
4. Fish (2559–2567).
5. Mantas (2569–2577).
6. God rays (blend SRC_ALPHA/ONE, depthMask false) (2579–2588).
7. Jellyfish (2590–2598).
8. Particles (blend SRC_ALPHA/ONE_MINUS_SRC_ALPHA, depthMask true restored) (2600–2610).
9. Beacons + radar (DOM/canvas) (2612–2627).

## 38. Appendix AC — Pointer Lock & Look Sensitivity

- Pointer lock requested on Dive In click (2222) and dblclick (2255–2258); catch swallowed.
- Pointer lock path sensitivity: yaw 0.0026, pitch 0.0024 (2268–2269).
- Drag path sensitivity: yaw 0.0042, pitch 0.0036 (2274–2275).
- `canvas.classList` toggles: `locked` (pointer lock), `dragging` (drag), `menu-blur` (menu) (35–37).

## 39. Appendix AD — Depth & Fog Constants

- Underwater fog coefficient: 0.0108 (world), 0.0112 (flora), 0.011 (fish), 0.0095 (manta), 0.0115 (jelly), 0.0052 (rays distance fade) (1259, 1299, 1354, 1387, 1421, 1319).
- Fog colour base: mix (0.014,0.105,0.170)→(0.055,0.285,0.370) by height (1262).
- Sun scatter exponent: 4.5 (1261).
- Tonemap: Reinhard-ish `col/(col+0.75)` (1269).

## 40. Appendix AE — Final Notes

- Source file has no tests, no build step, no dependencies — pure browser file.
- `window.__ABYSSAL__` (2332–2358) is the only external API; rebuild should retain for QA.
- All strings use em-dashes and typographic quotes; preserve encoding (UTF-8).
- Line count of source: 2,635 (verified).

## Handoff Summary (10 bullets)

1. Source is a WebGL2 single file (2,635 lines); there is **no WebGPU code at all** — `navigator.gpu` is never referenced (§5).
2. The blocky look is caused by `addBox` being the dominant primitive: shikhara tiers (870–883), torana arch (929), pillars (830–844), kunda steps (1659–1665) are all box stacks (§4).
3. Six source districts use IDs `harbor/bazaar/palace/temple/kunda/grotto` and a ~300 m map; remap to brief canonical IDs/centres and carry lore copy verbatim (§3.1).
4. Camera uses yaw/pitch with target damping and single-axis floor collision; no wall collision or walk mode — keep math, replace collision (§3.2).
5. Renderer has 8 GLSL shaders, no post FX, no MSAA beyond context flag, no culling/instancing/LOD; `getUniformLocation` called every frame (§3.3).
6. Geometry builders are in `MeshBuilder` (744–1100); only `addRockArch` is genuinely curved. Keep the builder pattern, replace primitives (§3.4).
7. HUD/sonar/lore/menu CSS+DOM (lines 53–293, 345–462) and Web Audio graph (2027–2104) are the strongest keepers; fix chime bypassing masterGain (2090).
8. Mobile handling is CSS-only + a 5-button pad (295–307, 435–447, 321–336); rebuild with virtual sticks and safe-area insets.
9. Fallback screen is hard-coded "WebGL Context Unavailable" (457–462); rebuild as WebGPU-first with WebGL2 compat mode rendering identical meshes.
10. Acceptance bar: zero validation errors, 60 fps desktop / 30 fps mobile, ≤500k tris, no box silhouettes, control parity, fallback renders same meshes (§8).
