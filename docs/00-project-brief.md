# Project Brief — The Abyssal Kingdom (Rebuild)

**Codename:** Submerged Swarna-Dwaraka
**Source build:** `../the_abyssal_kingdom_explore_submerged_swarna_dwaraka.html` (single file, 2,635 lines, 129,567 bytes)
**Target:** A single-file, native **WebGPU + WGSL** underwater exploration experience with authentic ancient Indian maritime architecture, zero external asset downloads, and first-class desktop + mobile controls.

This brief is the shared contract for the four Phase 1 research agents. Later documents may refine it, but must not contradict the frame, district IDs, or control grammar.

---

## 1. Non-negotiable technical direction

| Area | Decision |
|---|---|
| Rendering | Native `navigator.gpu` adapter/device, WGSL shaders, explicit pipelines, depth + MSAA, HDR post chain with bloom. |
| Geometry | 100% procedural, in-repo JavaScript/TypeScript buffers. No `.glb`, `.obj`, texture downloads, or CDN model assets. |
| Edges | Split-vertex hard normals on architectural edges, chamfers/bevels, multi-segment curved profiles. **No visible axis-aligned box silhouettes.** |
| Materials | Procedural stone/gold/coral/teal-water materials, normal-mapped relief, caustics, turbidity fog. |
| Fallback | If WebGPU is unavailable, a clearly-labelled WebGL2 compatibility mode renders the **same procedural meshes** with simplified shading. Never a blank screen, never placeholder boxes. |
| Performance | 60 fps desktop mid-range GPU / 30–60 fps modern mobile. Instanced batches, LOD tiers, frustum culling, no per-frame allocations in the render loop. |
| Input | Keyboard + mouse and touch share one action layer. No desktop-only dead ends. |

---

## 2. Canonical world frame

- Units: **metres**. `Y` up. `+X` = east. `+Z` = south (open ocean / harbor mouth). `-Z` = north (royal interior).
- Origin: centre of the submerged city, on the central palace plateau.
- Water surface: `y = +4`. Central sea-floor plateau: `y ≈ -38`. Harbor apron: `y ≈ -50`. Abyssal drop beyond the south wall: `y ≈ -95`.
- Normal swim band: `y = -4` to `y = -70`. Camera eye height above local floor: 3–6 m while swimming; 1.7 m in walk mode if implemented.
- City footprint: roughly **520 m (E–W) × 440 m (N–S)**, with the harbor extending to `z ≈ +330`.
- Compass rose on the sonar/HUD: north is up (`-Z`).
- Fast-travel destination = a safe, collision-free camera point 4–8 m above the local floor, looking at the district's hero silhouette.

---

## 3. Canonical six districts

IDs are stable and appear in UI, sonar, telemetry, save state, and fast-travel keys.

| # | ID | Display name | Provisional centre (x, z) | Role |
|---|---|---|---|---|
| 1 | `citadel` | Swarna Dwaraka Royal Citadel & Sabha Hall | `(0, -150)` | Royal palace, colonnaded sabha, stepped podium, private ghat. |
| 2 | `temple` | Sri Krishna Temple Complex & Mandapas | `(+155, -105)` | Multi-tier shikhara, gopura, mandapas, dhwaja stambha. |
| 3 | `harbor` | Outer Maritime Harbor, Lighthouse Piers & Torana Water-Gates | `(0, +230)` | Quays, piers, lighthouse, chained torana gate, sea walls. |
| 4 | `ghats` | Stepped Gomati Ghats & Sacred Tanks | `(-175, +15)` | Descending ghats, stepped kunda, shrines, floating lamps. |
| 5 | `guilds` | Merchant Guilds, Bridges & Bazaar Courtyards | `(-35, +45)` | Guild halls, arcaded bazaar, stone bridges, courtyards. |
| 6 | `residential` | Sunken Residential Quarters & Bastion Ramparts | `(+150, +75)` | Courtyard houses, lanes, wells, bastions, watchtowers. |

**Fast travel:** keys `1`–`6` map to the table above, in order. The HUD district bar, sonar pips, and mobile district sheet use the same order.

**Surroundings:** fortified sea wall ring with bastions from `x = -260..+260`, `z = -220..+165`; harbor mouth at `z = +230`; open abyssal plain and coral wilds beyond. The Gomati river channel enters from the north-west and runs south through the ghats into the harbor.

---

## 4. Control grammar (must match docs 01/04 and final build)

**Desktop**
- `W A S D` — planar swim (camera-relative)
- Mouse — look (pointer lock after click)
- `Space` — ascend; `C` — descend
- `Shift` — boost
- `1`–`6` — district fast travel
- `M` — sonar/map focus; `H` — collapse HUD; `Esc` — pause / release pointer
- `F` — toggle free-swim / gravity-walk (optional, only if collision is solid)

**Mobile / touch**
- Left virtual stick — planar movement (dead zone, analog magnitude)
- Right virtual stick / right-half drag — look
- Dedicated ascend + descend buttons (thumb-reachable, not overlapping the sticks)
- Boost button + district sheet; HUD collapses to a slim top bar
- Safe-area insets respected; landscape preferred, portrait supported with repositioned controls.

**Shared requirements**
- Pointer lock only after a user gesture; never trap touch users.
- All controls discoverable from the pause/help card.
- Reduced-motion option disables head bob and strong caustic motion.

---

## 5. Visual quality bar

1. Silhouettes read as **architecture**, not stacked boxes: tapered shikharas with vertical ribs, tiered gopura roofs, curved toranas, fluted columns, moulded plinths, corbelled eaves, finials.
2. Crisp, bevel-caught highlights on every major edge. No z-fighting on stepped surfaces.
3. The kingdom feels **monumental and dense**: 6 districts visible as distinct skyline clusters, 400+ m draw distance, layered parallax and fog.
4. Underwater atmosphere: dual caustics, god-rays, drifting particulates, kelp, coral overgrowth, silt, bioluminescent accents, restrained bloom.
5. UI is legible and cinematic: thin gold rules, serif display type, translucent deep-teal glass, sonar map, lore toasts. HUD can collapse fully.

---

## 6. Phase 1 document map

| File | Owner | Purpose |
|---|---|---|
| `docs/01-code-audit.md` | Agent 1 | What exists, why it looks blocky, why WebGPU never initialises, keep/replace table. |
| `docs/02-dwaraka-worldbuilding.md` | Agent 2 | Six-district masterplan, exact coordinates, scales, props, lore. |
| `docs/03-procedural-architecture-spec.md` | Agent 3 | Mesh algorithms, split normals, bevels, profiles, instancing, LOD. |
| `docs/04-webgpu-and-ux-spec.md` | Agent 4 | WebGPU/WGSL pipeline, atmosphere, post FX, desktop + touch UX. |
| `docs/05-visual-qa-log.md` | Main agent | Filled during Phase 3 browser verification. |

**Phase 1 rule:** research and write only. Do not modify the source HTML and do not create application code yet.
