# Procedural 3D Structural Engineering & Sharp-Edge Mesh Spec

**Codename:** Submerged Swarna-Dwaraka (rebuild)
**Owner:** Agent 3 (Procedural 3D Structural Engineering)
**Status:** Phase 1 — spec only. No app code, no HTML edits.
**Companion docs:** `00-project-brief.md`, `01-code-audit.md`, `02-dwaraka-worldbuilding.md`, `04-webgpu-and-ux-spec.md`

This document is the implementation contract for generating **100 % of the city's architecture procedurally in pure JavaScript** (ES modules inlined in one HTML file) with WGSL vertex input. It permanently replaces the "Minecraft box" look with razor-sharp bevelled edges, split-vertex normals, curved tapered shikharas, tiered gopura roofs, curved toranas, fluted columns, and instanced LOD batching. Zero external `.glb/.obj/textures`.

---

## 1. Coordinate & unit conventions

### 1.1 World frame

| Axis | Meaning | Direction |
|---|---|---|
| `+X` | East | right when facing north |
| `+Y` | Up | vertical |
| `+Z` | South | open ocean / harbour mouth |
| `-Z` | North | royal interior |
| units | metres | everything, no scale factors |

Right-handed, `Y`-up. Origin = centre of submerged city on the central palace plateau. Water surface `y = +4`. Central sea-floor plateau `y ≈ -38`. Harbour apron `y ≈ -50`. Abyssal drop beyond south wall `y ≈ -95`. City footprint ≈ 520 m (E–W) × 440 m (N–S), harbour extends to `z ≈ +330`.

### 1.2 Winding, depth, faces

- **Front face** = counter-clockwise (CCW) when viewed from outside. Back faces are culled (`cullMode: "back"`).
- Triangle vertex order in index buffer: `(i0, i1, i2)` such that `cross(p1-p0, p2-p0)` points **outward**.
- WebGPU NDC `z ∈ [0, 1]` (not [-1,1]). Depth compare `less` (or `less-equal` for skybox), depth write on for opaque, off for transparent.
- MSAA 4× on desktop, 2× or off on mobile (see §6.4).
- All transforms are column-major `mat4` (WGSL `mat4x4<f32>`), right-handed, Y-up.

### 1.3 Triangle budgets

Per-district **render** triangle targets (opaque, L0 hero, all instances expanded). Mobile = 0.45× of desktop on geometry segments.

| District | Desktop tris | Mobile tris | Draw calls (desktop) |
|---|---:|---:|---:|
| citadel | 95 000 | 43 000 | 42 |
| temple | 110 000 | 50 000 | 48 |
| harbor | 120 000 | 54 000 | 55 |
| ghats | 85 000 | 38 000 | 38 |
| guilds | 90 000 | 41 000 | 40 |
| residential | 130 000 | 59 000 | 60 |
| sea wall ring | 70 000 | 32 000 | 22 |
| wilds / coral | 30 000 | 14 000 | 18 |
| **Total** | **≈ 730 000** | **≈ 331 000** | **≈ 323** |

Global cap: **desktop ≤ 850 k tris**, **mobile ≤ 385 k tris**. Collision proxies ≤ 5 % of render tris per district (§8).

### 1.4 Canonical vertex format

One format for **all** procedural meshes. No packed format — keep it simple and debuggable; the cost is 48 bytes/vertex which is fine at these counts (~35 MB desktop).

```
struct Vertex {
  position: vec3<f32>   // offset 0,  location 0
  normal:   vec3<f32>   // offset 12, location 1
  uv:       vec2<f32>   // offset 24, location 2
  tangent:  vec4<f32>   // offset 32, location 3   (xyz = tangent, w = handedness ±1)
  color:    vec4<f32>   // offset 48, location 4   (per-vertex tint; per-instance tint multiplies in shader)
}
```

Stride = **64 bytes** (16 floats). Attribute locations 0..4. Index type: `Uint16` when vertex count ≤ 65 535 (most archetypes), `Uint32` otherwise (merged world chunks, terrain). Pick at build time per mesh: `indexType = (vCount <= 65535) ? "uint16" : "uint32"`.

Justification: split normals require duplicated vertices, so vertex count is high; a single wide format keeps one pipeline and one bind-group layout for the whole scene. Packed 16-bit positions would save memory but complicate bevelled meshes with large extents (520 m range needs 16-bit with origin offset per chunk — deferred to v2). Tangent stored as `vec4` with handedness avoids recomputing in shader and supports mirrored UVs.

---

## 2. Mesh data model

### 2.1 Interfaces (TypeScript-style, for documentation only)

```ts
type MaterialId = "stone_wet" | "stone_dry" | "gold" | "wood" | "coral" | "brick" | "marble" | "metal";
type LODTier = 0 | 1 | 2 | 3;   // 0 hero, 1 mid, 2 far, 3 impostor

interface Vertex { px,py,pz, nx,ny,nz, u,v, tx,ty,tz,tw, cx,cy,cz,cw: number; }

interface Mesh {
  positions: Float32Array;   // 3*n
  normals:   Float32Array;   // 3*n
  uvs:       Float32Array;   // 2*n
  tangents:  Float32Array;   // 4*n
  colors:    Float32Array;   // 4*n
  indices:   Uint16Array | Uint32Array;
  vertexCount: number;
  indexCount: number;
  bounds: { min: Float32Array(3); max: Float32Array(3); center: Float32Array(3); radius: number; };
  material: MaterialId;
  lod: LODTier;
}

interface InstanceBatch {
  archetypeId: string;       // e.g. "col_fluted_06m"
  mesh: Mesh;                // shared (L0 or chosen tier)
  instances: Float32Array;   // per-instance: mat4 (16) + tint rgba (4) + decayMask (1) + pad (3) = 24 floats
  instanceCount: number;
  capacity: number;          // grown by 1.5×
  material: MaterialId;
  lodBias: number;
}

interface MeshBuilder {
  // vertex/index scratch
  p: Float32Array; n: Float32Array; uv: Float32Array; t: Float32Array; c: Float32Array;
  idx: Uint32Array;          // always uint32 internally; downcast on finalize
  vCount: number; iCount: number; vCap: number; iCap: number;
  // API
  addVertex(px,py,pz, nx,ny,nz, u,v, cx,cy,cz,cw): number;   // returns vertex index
  addTriangle(a,b,c): void;
  addQuad(a,b,c,d): void;    // two tris (a,b,c),(a,c,d)
  addPolygon(verts: number[]): void;   // fan triangulation, convex only
  addRing(outer: Vec3[], inner: Vec3[]): void;  // annulus
  addLoft(rings: Vec3[][]): void;            // connect consecutive rings
  addLathe(profile: Vec2[], segs: number, smooth: boolean): void;
  addExtrusion(profile2D: Vec2[], height, capBevel, twist): void;
  addBevelBox(w,h,d, bevel, segs): void;
  transform(m: Mat4): void;   // apply to all vertices
  merge(other: MeshBuilder, m?: Mat4): void;
  computeBounds(): void;
  finalize(material: MaterialId, lod: LODTier): Mesh;
}
```

### 2.2 Capacity growth

Start `vCap = 256`, `iCap = 384`. On overflow: `newCap = max(needed, floor(cap * 1.5))`, allocate new typed arrays, `set()` old data, swap. Never shrink. Reuse scratch builders across archetypes by `reset()` (set counts to 0, keep capacity) to avoid GC. One global scratch `MeshBuilder` per worker thread is acceptable; the main thread uses one.

### 2.3 WGSL vertex input (must match §1.4)

```wgsl
struct VertexInput {
  @location(0) position: vec3<f32>,
  @location(1) normal:   vec3<f32>,
  @location(2) uv:       vec2<f32>,
  @location(3) tangent:  vec4<f32>,
  @location(4) color:    vec4<f32>,
};

struct InstanceInput {
  @location(5) m0: vec4<f32>,
  @location(6) m1: vec4<f32>,
  @location(7) m2: vec4<f32>,
  @location(8) m3: vec4<f32>,
  @location(9) tint: vec4<f32>,
  @location(10) decay: f32,
};
```

Vertex buffer layout: `arrayStride = 64`, stepMode `vertex`. Instance buffer: `arrayStride = 84` bytes (64 mat4 + 16 tint + 4 decay, padded), stepMode `instance`. Attributes 5–10.

### 2.4 Packed vs unpacked decision

Unpacked. Reasons: (a) bevelled meshes need sub-millimetre precision across 520 m → 32-bit float positions; (b) one pipeline for everything; (c) debuggability; (d) memory budget still met (§9). Revisit packed 16-bit with per-chunk origin only if mobile memory becomes a problem.

---

## 3. The sharp-edge normal doctrine (core fix)

### 3.1 Split-vertex normals

**Rule:** a vertex is shared between faces **only** when every adjacent face normal differs by less than the crease threshold (§3.2). Otherwise the vertex is **duplicated** — one copy per face (or per smooth group), each carrying its own normal. Never average normals across a hard edge. This is what kills the "Minecraft box" look: a chamfered cube has 24+ vertices (one per face-corner), not 8.

Consequences:
- Vertex count grows; that is the price of crisp edges. Budgets in §1.3 already account for it.
- UV seams and material boundaries also split (same vertex, different UV) — handle identically.
- Per-vertex `color` is part of the vertex, so tinted edges split too.

### 3.2 Crease-angle rule

Smooth (average) normals only when adjacent face normals differ **< 32°** (`0.5585 rad`). Hard split otherwise. Special cases:
- Lathe / cylinder seam: smooth along the meridian, but the **seam column is duplicated** with identical position/normal so the UV wrap does not create a lighting seam.
- Cylinder cap rim: the rim vertex belongs to both cap and side; split it (cap normal ≈ ±Y, side normal ≈ radial) → hard edge at the rim, which is physically correct.
- Loft rings: smooth along the ring (tangential), hard between rings if the ring radius changes faster than the threshold; default to smooth for shikhara storeys (taper is gradual) and hard for stepped pyramids.

### 3.3 Authoring rule

Primitives emit **hard faces by default**. Curved primitives (`lathe`, `loft`, `tubeAlongCurve`) opt into smooth normals with explicit seam duplication. `beveledBox`, `extrudedPolygon`, `steppedPyramid` are always hard. A primitive's `smooth` flag, when present, only affects whether adjacent faces within the same primitive are averaged — it never crosses a primitive boundary (merging does not recompute normals unless `recomputeNormals()` is called).

### 3.4 Algorithms

```js
// computeFaceNormal(p0,p1,p2) -> [nx,ny,nz] (not normalised ok, but normalise before use)
function computeFaceNormal(p0, p1, p2) {
  const e1 = [p1[0]-p0[0], p1[1]-p0[1], p1[2]-p0[2]];
  const e2 = [p2[0]-p0[0], p2[1]-p0[1], p2[2]-p0[2]];
  const n  = [e1[1]*e2[2]-e1[2]*e2[1],
              e1[2]*e2[0]-e1[0]*e2[2],
              e1[0]*e2[1]-e1[1]*e2[0]];
  const l = Math.hypot(n[0],n[1],n[2]);
  if (l < 1e-12) return [0,1,0];   // degenerate guard
  return [n[0]/l, n[1]/l, n[2]/l];
}

// computeSmoothNormals(mesh, creaseDeg=32)
// Averages face normals at vertices whose adjacent faces are within creaseDeg.
function computeSmoothNormals(mesh, creaseDeg = 32) {
  const cosThreshold = Math.cos(creaseDeg * Math.PI / 180);
  const n = mesh.vertexCount;
  // adjacency: for each vertex, list of (faceIndex, faceNormal)
  const adj = Array.from({length: n}, () => []);
  for (let f = 0; f < mesh.indexCount; f += 3) {
    const i0 = mesh.indices[f], i1 = mesh.indices[f+1], i2 = mesh.indices[f+2];
    const fn = computeFaceNormal(pos(i0), pos(i1), pos(i2));
    adj[i0].push({f, n: fn}); adj[i1].push({f, n: fn}); adj[i2].push({f, n: fn});
  }
  for (let v = 0; v < n; v++) {
    // group adjacent face normals by crease connectivity
    const groups = [];   // array of {normal: [3], members: []}
    for (const {n: fn} of adj[v]) {
      let placed = false;
      for (const g of groups) {
        if (dot(g.normal, fn) >= cosThreshold) {   // within crease
          g.normal = add(g.normal, fn); placed = true; break;
        }
      }
      if (!placed) groups.push({normal: [...fn], members: [fn]});
    }
    // if a vertex ends up in multiple groups -> it must be split (see splitByCrease)
    // For the single-group case, write averaged normal:
    if (groups.length === 1) {
      const g = groups[0]; const l = len(g.normal);
      mesh.normals[3*v]   = g.normal[0]/l;
      mesh.normals[3*v+1] = g.normal[1]/l;
      mesh.normals[3*v+2] = g.normal[2]/l;
    }
  }
  // multi-group vertices are handled by splitByCrease() before this is called
}

// splitByCrease(mesh, creaseDeg=32) -> new Mesh with duplicated vertices
function splitByCrease(mesh, creaseDeg = 32) {
  const cosT = Math.cos(creaseDeg * Math.PI / 180);
  // map oldVertex -> list of smooth-group keys; group key = sorted face indices in that group
  // Simplified: for each face, for each of its 3 verts, decide whether to reuse an existing
  // split vertex or create a new one based on (oldVertex, faceNormalGroup).
  const keyOf = (oldV, fn) => oldV + "|" + fn.map(x=>x.toFixed(4)).join(",");
  // First pass: assign each (vertex, incident face) to a group id.
  // Implementation: iterate faces; for each corner, find or create a new vertex whose
  // accumulated normal is compatible (dot >= cosT) with this face's normal.
  const newVertexFor = new Map();   // "oldV|groupHash" -> new index
  const out = new MeshBuilder();
  // We'll rebuild indices: for each original triangle, emit a new triangle
  // referencing freshly resolved (possibly duplicated) vertices.
  const triCount = mesh.indexCount / 3;
  const newIdx = new Uint32Array(mesh.indexCount);
  for (let t = 0; t < triCount; t++) {
    const i0 = mesh.indices[3*t], i1 = mesh.indices[3*t+1], i2 = mesh.indices[3*t+2];
    const fn = computeFaceNormal(pos(mesh,i0), pos(mesh,i1), pos(mesh,i2));
    for (let k = 0; k < 3; k++) {
      const oldV = [i0,i1,i2][k];
      // group hash = quantised normal of this face (all faces in a smooth group share ~normal)
      const gh = fn.map(x => Math.round(x*100)).join(",");
      const key = oldV + "|" + gh;
      let nv = newVertexFor.get(key);
      if (nv === undefined) {
        nv = out.vCount;
        newVertexFor.set(key, nv);
        copyVertex(out, mesh, oldV);   // copies pos/uv/color; normal overwritten below
        out.normals[3*nv]   = fn[0];
        out.normals[3*nv+1] = fn[1];
        out.normals[3*nv+2] = fn[2];
      } else {
        // accumulate normal if still within crease (compatibility already ensured by group hash bucketing)
        // (no-op for hard split; for smooth we'd average — handled by computeSmoothNormals on the result)
      }
      newIdx[3*t+k] = nv;
    }
  }
  // Then average normals per duplicated-vertex group where faces were within crease:
  // (run computeSmoothNormals on `out` with the same threshold to finalise)
  computeSmoothNormals(out, creaseDeg);
  return out.finalize(mesh.material, mesh.lod);
}
```

Note: the group-hash bucketing above is a simplification. A robust implementation builds an adjacency list per vertex, clusters incident faces by normal (dot ≥ cosT, transitive closure), and emits one vertex per cluster. Use the cluster approach in production; the hash version is acceptable for axis-aligned / faceted primitives where face normals are few and distinct.

### 3.5 Tangent generation (MikkTSpace-lite)

Per-vertex, after normals are final. For each triangle, compute edge vectors and delta UVs, form T and B, orthogonalise against N with Gram-Schmidt, accumulate into the vertex, then orthonormalise and compute handedness.

```js
function generateTangents(mesh) {
  const n = mesh.vertexCount;
  const tan = new Float32Array(3*n);   // accumulated (non-normalised)
  const bit = new Float32Array(3*n);
  for (let f = 0; f < mesh.indexCount; f += 3) {
    const i0=mesh.indices[f], i1=mesh.indices[f+1], i2=mesh.indices[f+2];
    const p0=pos(mesh,i0), p1=pos(mesh,i1), p2=pos(mesh,i2);
    const uv0=uv(mesh,i0), uv1=uv(mesh,i1), uv2=uv(mesh,i2);
    const e1=[p1[0]-p0[0],p1[1]-p0[1],p1[2]-p0[2]];
    const e2=[p2[0]-p0[0],p2[1]-p0[1],p2[2]-p0[2]];
    const du1=uv1[0]-uv0[0], dv1=uv1[1]-uv0[1];
    const du2=uv2[0]-uv0[0], dv2=uv2[1]-uv0[1];
    const det = du1*dv2 - du2*dv1;
    if (Math.abs(det) < 1e-12) continue;     // degenerate UV -> skip, tangent = fallback
    const r = 1/det;
    const T=[(e1[0]*dv2 - e2[0]*dv1)*r, (e1[1]*dv2 - e2[1]*dv1)*r, (e1[2]*dv2 - e2[2]*dv1)*r];
    const B=[(e2[0]*du1 - e1[0]*du2)*r, (e2[1]*du1 - e1[1]*du2)*r, (e2[2]*du1 - e1[2]*du2)*r];
    for (const vi of [i0,i1,i2]) {
      for (let k=0;k<3;k++){ tan[3*vi+k]+=T[k]; bit[3*vi+k]+=B[k]; }
    }
  }
  for (let v=0; v<n; v++) {
    const N=[mesh.normals[3*v],mesh.normals[3*v+1],mesh.normals[3*v+2]];
    const T=[tan[3*v],tan[3*v+1],tan[3*v+2]];
    // Gram-Schmidt: T' = T - (T·N) N
    const d = T[0]*N[0]+T[1]*N[1]+T[2]*N[2];
    const Tx = T[0]-d*N[0], Ty=T[1]-d*N[1], Tz=T[2]-d*N[2];
    const tl = Math.hypot(Tx,Ty,Tz);
    if (tl < 1e-8) {   // fallback: pick an axis not parallel to N
      const ax = Math.abs(N[1]) < 0.9 ? [0,1,0] : [1,0,0];
      // cross N x ax
      const cx=N[1]*ax[2]-N[2]*ax[1], cy=N[2]*ax[0]-N[0]*ax[2], cz=N[0]*ax[1]-N[1]*ax[0];
      const cl=Math.hypot(cx,cy,cz);
      mesh.tangents[4*v]=cx/cl; mesh.tangents[4*v+1]=cy/cl; mesh.tangents[4*v+2]=cz/cl;
      mesh.tangents[4*v+3]=1; continue;
    }
    const Txn=Tx/tl, Tyn=Ty/tl, Tzn=Tz/tl;
    // handedness: sign of (N x T)·B
    const cx=N[1]*Tzn-N[2]*Tyn, cy=N[2]*Txn-N[0]*Tzn, cz=N[0]*Tyn-N[1]*Txn;
    const handed = (cx*bit[3*v]+cy*bit[3*v+1]+cz*bit[3*v+2]) < 0 ? -1 : 1;
    mesh.tangents[4*v]=Txn; mesh.tangents[4*v+1]=Tyn; mesh.tangents[4*v+2]=Tzn;
    mesh.tangents[4*v+3]=handed;
  }
}
```

Seam handling: UV seams (e.g. lathe wrap) duplicate the seam column; tangents on both sides are computed independently and may differ in direction — that is correct for normal maps painted in tangent space per-UV-island. For continuous normal maps across a seam, paint in world-space or ensure UVs are continuous.

### 3.6 Winding & double-sided rules

- Opaque architecture: single-sided, CCW front, `cullMode: "back"`.
- Thin geometry (petals, leaves, torana ribbons, jali screens, flags): **double-sided** — emit both windings `(a,b,c)` and `(a,c,b)`, or use `cullMode: "none"` with a `@builtin(front_facing)` branch in the fragment shader to flip the normal: `if (!frontFacing) { n = -n; }`. Prefer the shader branch (one draw call) over duplicated triangles unless the material needs distinct front/back shading.
- Water surface, particles: separate pipelines.

### 3.7 Validation (dev assertions)

`validateMesh(mesh)` runs in dev builds (gated by `DEV = true`):

1. `vertexCount > 0`, `indexCount % 3 === 0`, `indexCount >= 3`.
2. Every index in `[0, vertexCount)`.
3. No NaN/Infinity in any attribute.
4. Every normal has length ∈ `[0.999, 1.001]` (unit length).
5. Every triangle area > `1e-12` (no zero-area / degenerate).
6. For closed meshes (`mesh.closed === true`): signed volume > 0 (outward orientation). Compute via divergence theorem: `V = (1/6) Σ (p0 · (p1 × p2))`. Positive = CCW-outward.
7. Seam normal continuity: for meshes tagged `seamPairs: [[i,j],...]`, assert `dot(n_i, n_j) > 0.99`.
8. Bounds: `min ≤ max` per axis, radius = 0.5 * max extent, center = 0.5*(min+max).
9. Triangle budget: `indexCount/3 ≤ mesh.triangleBudget`.

On failure: `console.error` with mesh id and the failing check; in dev, throw. Never ship a mesh that fails validation without an explicit `mesh.validatedOverride = true` (logged).

---

## 4. Primitive library

All primitives return a `MeshBuilder` (or mutate one passed in). Segments default to the LOD-aware values in §6.3. Formulas use metres.

### 4.1 `beveledBox(w, h, d, bevel, segs = 1)`

The anti-Minecraft workhorse. A box whose 12 edges are chamfered by `bevel` and 8 corners are cut. `bevel` ∈ `[0, min(w,h,d)/4]`. `segs` = number of segments along the bevel (1 = single chamfer facet; 2+ = rounded bevel).

Vertex math (single-segment chamfer, `segs=1`):
- 6 flat faces, each shrunk by `bevel` on all sides → 6 rectangles.
- 12 edge strips (quads) connecting adjacent faces.
- 8 corner triangles (or quads if segs>1).
- Total: **24 vertices** (one per face-corner of the chamfered polytope) — wait, recount: a chamfered cube has 14 faces (6 octagons + 8 triangles? no). Let's be precise.

Chamfered cube topology (Archimedean truncated cube, single cut per edge):
- Faces: 6 octagons (original faces, corners cut) + 8 triangles (corner cuts) = 14 faces.
- Edges: 36. Vertices: 24 (each original vertex replaced by a triangle; 8 triangles × 3 = 24, each vertex shared by 2 octagons + 1 triangle).
- With split (hard) normals: **24 vertices** minimum (one per corner-triangle vertex; octagon vertices coincide geometrically but are split by face normal → actually each geometric vertex belongs to 3 faces → 3 copies). Realistic split count: 6 octagons × 8 verts = 48 (with duplicates at cuts) + 8 triangles × 3 = 24 → dedupe shared → **48 unique split vertices** for `segs=1`. For `segs=2` (two facets per bevel): ~96. For `segs=4` (rounded): ~192.

Implementation: build as 3 orthogonal slabs. Simpler robust approach — generate the 6 faces as polygons with chamfered corners, then the 12 edge quads and 8 corner triangles, using a helper that places a vertex at each (face, corner) pair. Pseudocode:

```js
function beveledBox(b, w,h,d, bevel, segs=1) {
  const hw=w/2, hh=h/2, hd=d/2, c=bevel;
  // 8 corner positions of the INNER (un-chamfered) box are replaced by
  // chamfer planes. We generate per-face polygons.
  // Face +X (right): rectangle in YZ, corners cut by c.
  // vertices (for one face) at (hw, ±(hh-c), ±(hd-c)), (hw, ±hh, 0?) ...
  // Use the "offset planes" method:
  // For axis A, face at +A: generate a grid of (segs+1) x (segs+1) quad strip
  // between the two adjacent bevel surfaces. This is robust and uniform.
  // ...
  // (see snippet §11)
}
```

Recommended: implement via **three pairs of bevel surfaces** — for each of the 6 faces, emit a central rectangle plus 4 edge strips plus 4 corner patches, all as quads, with normals = face normal (hard). This guarantees no T-junctions if `segs` matches on adjacent faces (it does, since `segs` is global). Vertex counts: `6*(segs+1)^2 + 12*segs*(segs+1) + 8*segs^2` ≈ for segs=1: 6*4 + 12*1*2 + 8*1 = 24+24+8 = 56 (with splits → ~48 after dedup of geometrically-coincident-but-normal-differing; fine). Budget it as **≈ 48 (segs=1), ≈ 96 (segs=2), ≈ 200 (segs=4)**.

### 4.2 `extrudedPolygon(profile2D, height, capBevel, twist=0)`

Extrude a 2D polygon (array of `{x,z}`) vertically by `height`. Profile may be convex or concave (ear-clipping triangulation for caps). `capBevel` chamfers the top/bottom rims. `twist` rotates the top profile by `twist` radians around Y (for twisted pillars).

- Bottom cap: triangulated polygon at y=0.
- Top cap: triangulated polygon at y=height, rotated by `twist`.
- Sides: for each profile edge, a quad strip (or `segs` strips if twist ≠ 0, to approximate the twist as a ruled surface). With twist, split each side into `ceil(|twist|/0.15)` segments (max 8) to keep the twist smooth.
- Cap bevel: apply `beveledBox`-style chamfer to the rim (inset by `capBevel`).
- Vertex count ≈ `2*P + 2*P*sideSegs` where P = profile vertex count. For an octagonal plinth (P=8, sideSegs=1): ≈ 32.

### 4.3 `mouldingStack(profile)`

A 2D moulding profile (array of `{r, y}` in the radial-vertical plane) is extruded along a closed plan curve (rectangular or octagonal). Implementation: treat as a `loft` of identical profiles placed along the plan curve, OR as an extrusion of the profile along the curve normal. Simplest robust: sample the plan curve into N points, at each build the profile cross-section in the plane perpendicular to the curve tangent, connect rings with `addLoft`. For rectangular plans, N = 4*segs (segs≥2 per side) to keep corners sharp (bevel the corners separately, or use a high seg count and let the corner vertices create a chamfer).

Moulding profiles (2D `{dr, dy}` relative to the wall face):
- **fillet:** quarter circle radius r: `(r*(1-cos t), r*sin t)`, t∈[0,π/2].
- **torus:** semicircle radius r: `(r - r*cos t, r*sin t)`.
- **scotia:** concave quarter circle.
- **ogee:** S-curve: combine two quarter circles of radii r1, r2.

### 4.4 `lathe(profile2D, radialSegments, smooth=true)`

Revolve a 2D profile `{r, y}` (r ≥ 0) around the Y axis. `radialSegments` (default 16 desktop / 10 mobile). If `smooth`, normals are the analytical normal of the generating curve (computed from profile tangents) — this gives perfect smooth shading without averaging. If `!smooth`, each quad gets a flat face normal (faceted, e.g. for amalaka ribs).

Seam: duplicate the last column (angle = 2π) as a copy of the first (angle = 0) with identical position/normal/UV (u=1 vs u=0) — this makes the UV wrap and the lighting seamless.

Vertex count = `(radialSegments+1) * profilePoints`. For a kalasha (profile 12 pts, 16 segs): 13*17 ≈ 221 vertices, 12*16*2 ≈ 384 tris.

Formulas:
```
for i in 0..radialSegments:
  theta = 2π * i / radialSegments
  c = cos(theta); s = sin(theta)
  for j in 0..profilePoints-1:
    r = profile[j].r; y = profile[j].y
    x = r*c; z = r*s
    // normal from profile tangent:
    dr = profile[j+1].r - profile[j-1].r (clamped at ends)
    dy = profile[j+1].y - profile[j-1].y
    // tangent in (r,y) plane: (dr, dy); normal = (dy, -dr) normalised, then rotated by theta
    n_r = dy; n_y = -dr; l = hypot(n_r, n_y)
    nx = (n_r/l)*c; ny = n_y/l; nz = (n_r/l)*s
    uv = (i/radialSegments, j/(profilePoints-1))
```

### 4.5 `loft(rings)`

Connect a sequence of closed rings (each an array of `Vec3`) into a surface. Rings may have different vertex counts — resample to the max count using arc-length parameterisation before connecting. Connect ring k to ring k+1 with quads (i,i+1,k)-(i+1,i+1,k+1). Cap ends with `addPolygon` (triangulated). Smooth normals along rings (tangential) and between rings if `smoothBetween` (default true for shikhara).

Vertex count ≈ `rings.length * ringSegs`. For a 7-tier shikhara (8 rings × 16 segs): ≈ 128 verts, ~224 tris (sides) + caps.

### 4.6 `tubeAlongCurve(curve, radiusFn, sides)`

Sweep a circle of `radiusFn(t)` along a 3D curve (array of `Vec3` + tangents). Generate `sides` (default 12) quads per segment. Normals = radial (smooth around the tube, hard along segments if the curve bends sharply — default smooth, since torana arches are smooth).

Binormal/normal frame via parallel transport (avoids twist). Vertex count ≈ `curvePoints * sides`.

### 4.7 `flutedColumn(radius, height, flutes, entasis, capitalType)`

- Shaft: lathe of a profile generated with entasis. Base profile is a vertical line at `r(t)`; `flutes` notches are carved by modulating the radius: `r(theta, y) = r_entasis(y) + fluteDepth * (cos(flutes*theta) - 1)/2`? Actually flutes are concave notches; use `r = r_entasis(y) * (1 - fluteDepth * (0.5 + 0.5*cos(flutes*theta)))` clamped to ≥ r_entasis - fluteDepth. Simpler: build the shaft as a lathe where the radial profile is sampled at `flutes*segsPerFlute` angular positions, with radius modulated by the flute curve (semicircular notch cross-section).
- **Entasis formula:** `r(y) = r0 * (1 - e*y/H + (e*y/H)^2 * 0.5)`? Standard entasis: radius decreases slightly toward top then the curve is convex. Use `r(t) = r_base * (1 - 0.035*t + 0.02*t^2)` for t∈[0,1] (y = t*H), giving ~3.5 % narrowing with a slight belly. `r_base = radius`, `r_top = 0.965*radius` (classical ~1/3 reduction of the base bulge). Clamp `r_top ≥ 0.85*r_base`.
- Capital: bracket capital = a stack of: abacus (beveled box), volutes (lathe of a spiral-ish profile, or simplified as 4 curved brackets = extruded polygons), and a bell (lathe of a concave curve). Construction: place abacus on top, then 4 brackets at 90° (each an extruded polygon curving down), then bell.
- Base: plinth (beveled box) + torus moulding.
- Vertex count ≈ shaft 16 segs × (flutes*2+1) radial samples × 2 (height samples) ≈ for 12 flutes, 24 radial samples × 2 height = 48 profile pts × 17 segs = 816 verts; capital ~300; base ~120. Total ≈ 1 200 verts / 2 000 tris. LOD1: 8 segs, 6 flutes → ~400 verts.

### 4.8 `steppedPyramid(tiers, inset, height)` / `steppedGhat(steps, riser, tread, width)`

Stepped pyramid: for each tier k (0..tiers-1), a beveled box of size `(w - 2*k*inset, tierH, d - 2*k*inset)` stacked at y = k*tierH, tierH = height/tiers. Top tier may be a smaller beveled box or a flat platform. Inset default = 0.4 m, tierH default = 0.9 m, min 3 tiers.

Stepped ghat: for step i (0..steps-1): a box of `(width, riser, tread)` at y = i*riser, z = i*tread, with a nosing overhang of 0.03 m on the tread (small extra box) and a 0.02 m chamfer. Steps ≥ 6, riser 0.15–0.18 m, tread 0.28–0.32 m (human stair proportions). Add side walls (battered, beveled) enclosing the flight. Landings every 8–12 steps: a wider platform 1.5× tread.

No z-fighting: ensure adjacent boxes share an edge, not a face; inset top surfaces by 0.001 m where they overlap, or better, make each step's top surface slightly smaller than the tread (nosing). Use the nosing approach — no overlap at all.

### 4.9 `barrelVaultRoof(span, rise, length, tiers)`

A gopura roof: a barrel vault (semicircular or pointed arch extruded along `length`) with `tiers` stacked cornices. Implementation:
- Vault: loft of `tiers+1` arch curves (each a semicircle/pointed arch of width `span - 2*k*inset`, rise `rise - k*0.3`) along the length, with end caps (triangulated arches).
- Each tier adds a cornice moulding (mouldingStack of a cyma recta profile) around the vault perimeter.
- Top: a row of kalashas (lathe) along the ridge.
- Vertex count ≈ vault 16 segs × (tiers+1) arch samples × 2 + cornices ≈ 2 500–4 000 verts for 5 tiers.

### 4.10 `archCurve(span, rise, type)`

Returns an array of `Vec3` points forming an arch. Types:
- `circular`: semicircle, centre at (0, rise, 0)? Actually centre at (span/2, 0) in the 2D plane; arc from (-span/2,0) to (span/2,0) peaking at (0, rise) with rise = span/2. For rise ≠ span/2, use a circular arc through the three points (−span/2,0),(0,rise),(span/2,0): radius R = (span² + 4*rise²)/(8*rise), centre at (0, rise - R).
- `pointed`: two circular arcs meeting at an apex; each arc spans from base to apex with radius R = (span/2)²/(2*rise) + rise/2; apex angle can be 60/90/120° (Gothic/ogee). Default apex angle 90° (equilateral-ish).
- `catenary`: y = a*cosh(x/a) - a + rise, solve a for y(±span/2)=0. Numerically (Newton, 8 iters).
- `ogee`: S-curve = concave lower + convex upper; combine a circular arc (lower, centre above) and a smaller circular arc (upper, centre below) meeting tangentially at the inflection point.

Sampling: N = max(8, ceil(span / 0.25)) points (one voussoir block per ~0.25 m). Each point also gets a normal (radial for circular). Voussoir blocks: optional — extrude the arch curve into blocks of width 0.25 m with bevelled joints (adds realism, +3× verts; use only on hero arches).

Torana (free-standing gate) = two vertical pillars (fluted columns, no flutes or 4 flutes) + an archCurve lintel spanning between them, with bracket figures abstracted as small beveled boxes, plus a finial (kalasha lathe) at the apex.

### 4.11 Additional optional primitives

- `corrugatedRoof(span, length, amplitude, period)`: sine-wave extrusion; for courtyard house roofs. Normals from derivative.
- `tiledSlope`: not needed; use corrugatedRoof with a step function for tiles (or skip — tiled look via normal map).

---

## 5. Architectural recipes

Each recipe: parameter schema, tier counts, proportions, vertex/triangle estimate, LOD variants. All dimensions in metres. District centres from the brief (§2 of `00-project-brief.md`).

### 5.1 Nagara/Maru-Gurjara shikhara temple

Parameters:
```
temple({ cx, cz, baseW=18, baseD=18, jagatiH=1.2, sanctumW=6, mandapaW=14,
         tiers=7, tierInset=0.6, tierH=1.1, shikharaH=22, ribs=8,
         amalakaR=1.4, kalashaH=2.0 })
```
Composition:
1. Jagati (platform): beveledBox(baseW+2, jagatiH, baseD+2, 0.15, 2) with mouldingStack (torus+fillet) around rim.
2. Sanctum (garbhagriha): beveledBox(sanctumW, sanctumW*1.4, sanctumW, 0.1, 1), centred, on jagati.
3. Mandapa: extrudedPolygon(octagon profile of radius mandapaW/2, height 4.5, capBevel 0.08, twist 0) in front (south side), open columns.
4. Shikhara: loft of 8 rings. Ring k (k=0..7): radius = (sanctumW/2 + 0.4) * (1 - 0.06*k) + rib bulge; height = jagatiH + sanctumH + k*tierH. The silhouette is NOT a straight cone: add a **curvature** `r(k) = r0 * (1 - 0.04*k - 0.015*k²)` and a slight waist at tier 3 (multiply by 0.97). Ribs = 8 vertical ridges: modulate radius by `1 + 0.04*cos(ribs*theta)` on every other ring; smooth between. Top ring radius ≈ 0.6 m.
5. Amalaka: lathe of a notched-disc profile (radius amalakaR, thickness 0.4, 8 notches) at top of shikhara.
6. Kalasha: lathe (profile: base disc, neck, bulb, point) height kalashaH, on top of amalaka.
7. Dhwaja stambha: flutedColumn(r=0.25, h=8, flutes=8, entasis 0.02, capital "simple") 10 m south of mandapa.

Estimate: jagati 200 + sanctum 120 + mandapa 400 + shikhara 8 rings × 16 segs = 128 verts / 224 tris (sides) + caps + amalaka 150 + kalasha 220 + dhwaja 900 + 4 mandapa columns (4 × 1 200) = ~5 900 verts / ~9 500 tris. LOD1: shikhara 12 segs, 5 tiers, no ribs modulation → ~3 500 tris. LOD2: 8 segs, 3 tiers, shikhara as tapered cylinder → ~1 200 tris.

### 5.2 Dravidian gopura

Parameters:
```
gopura({ cx, cz, baseW=24, baseD=8, height=32, tiers=6, tierInset=0.9, 
         tierH=4.0, vaultRise=3.0 })
```
Composition:
1. Base gateway: extrudedPolygon(rectangle baseW×baseD, height 6, capBevel 0.1) with a central opening (subtract a beveled box opening via two side walls + lintel, or build as 4 walls).
2. Tiers 0..5: each a beveledBox(baseW - 2*k*inset, tierH, baseD - 2*k*inset*0.6, 0.12, 1) stacked, with mouldingStack (cyma recta) at top of each.
3. Crown: barrelVaultRoof(span=baseW - 2*5*inset, rise=vaultRise, length=baseD - 2*5*inset*0.6, tiers=2) on top tier, oriented east-west (vault axis = X).
4. Kalasha row: 7 kalashas (lathe) along the ridge, spaced 2 m.
5. Stair access: steppedGhat on the interior south side.

Estimate: base 300 + 6 tiers × 200 = 1 200 + vault 3 000 + kalashas 7×220 = 1 540 + stairs 400 ≈ 6 400 verts / 10 000 tris. LOD1: 4 tiers, vault 12 segs → 4 500 tris. LOD2: 2 tiers + box crown → 1 500 tris.

### 5.3 Torana archway

Parameters:
```
torana({ cx, cz, span=6, rise=7, type="ogee", pillarR=0.45, flutes=4,
         finialH=1.6, doubleSided=true })
```
Composition:
1. Two pillars: flutedColumn(r=pillarR, h=rise+1, flutes, entasis 0.03, capital "bracket") at x = ±span/2.
2. Lintel: archCurve(span, rise, type) as a tubeAlongCurve (radius 0.35, sides 10) for the main arch; plus a second inner arch (radius 0.2) for a double-arched torana. Voussoir blocks on hero (archetype "torana_hero").
3. Brackets: 4 small beveled boxes (0.4×0.3×0.3) at the springing points.
4. Finial: kalasha at apex, plus a small chakra disc (lathe of a flat disc with 8 spokes = extruded polygon).
5. If water-gate: add a second torana behind, rotated 180°, connected by side walls (extrudedPolygon) forming a gateway tunnel.

Double-sided: torana ribbons (if any decorative bands) and the inner arch faces use `cullMode: "none"` with normal flip.

Estimate: 2 pillars 2×1 200 = 2 400 + arch tube 2× (20 pts × 10 sides = 200 verts) = 400 + finial 220 + brackets 4×48 = 192 ≈ 3 200 verts / 5 000 tris.

### 5.4 Royal sabha hall

Parameters:
```
sabhaHall({ cx, cz, w=40, d=28, h=9, cols=6, rows=4, colR=0.55,
            colH=6.5, bracketCap=true, jali=true })
```
Composition:
1. Plinth: steppedPyramid(tiers=3, inset=0.5, height=1.8) sized w+4 × d+4, with mouldingStack.
2. Floor: beveledBox(w, 0.3, d, 0.05, 1).
3. Colonnade: grid of `cols×rows` fluted columns (colR, colH) on the plinth, spaced evenly; each with bracket capital.
4. Beams: extrudedPolygon(rectangular profile 0.4×0.6, length = span between columns) connecting capitals along rows and columns (lintels).
5. Roof: tiered roof = 3 levels of beveled boxes decreasing in size, each with a mouldingStack cornice; top level has a small shikhara (5 tiers, §5.1 shrunk).
6. Jali screens: extrudedPolygon of a jali pattern (perforated wall) between selected columns — implement as a plane with holes: build as many small beveled boxes (the solid parts) or as a single mesh with a texture-less cutout via alpha. Recommended: solid jali = grid of small vertical/horizontal stone bars (extrudedPolygon bars) — more tris but no alpha sorting. Budget 800 tris per screen.
7. Interior: shell only — back faces of walls with a darker tint; no full interior geometry (cheap).

Estimate: plinth 600 + floor 48 + columns 24×1 200 = 28 800 + beams ~2 000 + roof 3×400 = 1 200 + jali 4×800 = 3 200 + interior shell 500 ≈ 36 300 verts / ~55 000 tris. LOD1: 12 columns, 2 roof tiers, no jali bars (solid panels) → 22 000 tris. LOD2: 8 columns, single roof box → 6 000 tris.

### 5.5 Fluted colonnade

Parameters:
```
colonnade({ cx, cz, count=12, spacing=3.0, radius=0.4, height=6.0,
            flutes=12, entasis=0.03, capital="bracket", row=1 })
```
Single row (or two parallel rows) of fluted columns with lintel beam on top. Each column instance is the same archetype `col_fluted_*` (instanced). The lintel is one extrudedPolygon spanning the whole row. Estimate: 12 instances (shared mesh, 1 draw call) + lintel 200 verts. Per-instance mesh ≈ 1 200 verts.

### 5.6 Stepped ghat & kunda

Parameters:
```
ghat({ cx, cz, steps=18, riser=0.17, tread=0.30, width=24, 
       landingsEvery=9, sideWallH=1.2, niches=6 })
kunda({ cx, cz, w=14, d=14, depth=6, steps=4, shrine=true })
```
Ghat: flights descending south toward water; side walls (battered beveled boxes) enclosing; niches (small beveled boxes with a recess) every 3 steps holding lamps; chhatris (small canopies = 4 columns + roof) at landings. Waterline at y = -? (local floor). Add a waterline treatment: a thin box (0.05 m) at the water surface colour, plus silt accumulation (darker tint) on submerged steps.

Kunda: a stepped tank — 4 tiers of beveled boxes decreasing inward, each with a moulding; water surface at the bottom; a small shrine (mini temple, §5.1 shrunk) on one side; oil-lamp pillars around.

Estimate ghat: 18 steps × (width/0.5) quads ≈ 18×48 = 864 + side walls 2×300 + niches 6×80 = 480 + chhatris 2×400 = 800 ≈ 2 440 verts / 3 800 tris. Kunda: 4 tiers × 800 = 3 200 + shrine 2 000 + lamps 8×200 = 1 600 ≈ 6 800 verts / 10 000 tris.

### 5.7 Fortified sea wall

Parameters:
```
seaWall({ loop: "rect", xRange=[-260,260], zRange=[-220,165],
          height=8, merlonH=1.2, merlonSpacing=2.5, bastionEvery=60,
          battered=0.15 })
```
Composition:
- Wall: extrudedPolygon of the loop (a closed polygon of the rectangle with harbour gap), height, with a batter (bottom wider than top by `battered` per side) — implement as a loft of two rings (bottom ring inset outward by battered, top ring at wall top).
- Merlons: beveledBox(merlonSpacing*0.5, merlonH, wallThickness+0.3) placed every `merlonSpacing` along the top, alternating with crenels (gaps).
- Bastions: at every `bastionEvery` metres, a larger beveled box (4×4 m) protruding outward with arrow slits (small vertical boxes recessed).
- Torana water-gate: one §5.3 torana at the harbour mouth (z≈+230), scaled 1.5×, with a chained gate (tubeAlongCurve for chains).
- Arrow slits: vertical thin boxes (0.15×0.8×0.3) recessed into wall.

Estimate: wall loft ~ (perimeter/2)*2 rings ≈ 1 200 verts × 2 = 2 400; merlons ~ 200 × 48 = 9 600; bastions 12 × 600 = 7 200; gate 3 200 (scaled) ≈ 22 400 verts / 35 000 tris. LOD1: merlons every 5 m, 6 bastions → 16 000 tris. LOD2: solid wall + 4 bastions, no merlons → 5 000 tris.

### 5.8 Lighthouse

Parameters:
```
lighthouse({ cx, cz, baseR=4, shaftH=22, tiers=4, balconyR=5.5,
             chamberH=3, finialH=2 })
```
Composition:
1. Base: stepped octagonal base (steppedPyramid with 4 tiers, octagonal extrudedPolygon) height 4.
2. Shaft: octagonal extrudedPolygon, tapering from baseR to 0.7*baseR over shaftH, with a slight entasis bulge; fluted optional (4 flutes). Windows (small recessed boxes) every 4 m.
3. Balcony: beveledBox ring (extrudedPolygon of an annulus) at top of shaft, with a railing (tubeAlongCurve).
4. Fire chamber: beveled box (chamber) with 4 windows, topped by a small dome (lathe of a hemisphere).
5. Finial: kalasha + spike (cone lathe).

Estimate: base 800 + shaft 400 + balcony 300 + chamber 200 + dome 150 + finial 220 ≈ 2 070 verts / 3 200 tris.

### 5.9 Courtyard house

Parameters:
```
courtyardHouse({ cx, cz, w=9, d=11, wallH=3.2, courtyardW=4, 
                 courtyardD=5, roofPitch=0.35, jali=true })
```
Composition:
1. Plinth: beveledBox(w+0.4, 0.3, d+0.4, 0.08).
2. Walls: extrudedPolygon of the house outline with a courtyard hole (build as 4 wall segments + courtyard walls). Height wallH, capBevel 0.05.
3. Doorway: torana (§5.3 shrunk, span 2, rise 2.6) on the south wall.
4. Jali window: one jali screen on east wall.
5. Roof: corrugatedRoof or sloped tiled roof — 4 sloped planes (extrudedPolygon triangles) meeting at a ridge; or a single hipped roof as a loft of two rings. Use 4 sloped beveled boxes for simplicity.
6. Parapet: low beveled box around roof edge.
7. Interior shell: back faces only (cheap).

Estimate: plinth 48 + walls 600 + doorway 600 + jali 800 + roof 4×200 = 800 + parapet 200 + interior 100 ≈ 3 148 verts / 4 800 tris. LOD1: no jali bars (solid), simpler roof → 2 500 tris. LOD2: box house → 600 tris.

### 5.10 Other props

- **Guild hall / bazaar arcade:** plinth + 6-arch arcade (archCurve × 6, tubeAlongCurve) + upper storey with jali + sloping roof. Estimate 8 000 verts.
- **Stone bridge:** extrudedPolygon deck + archCurve underside (3 arches) + parapets (beveled boxes with merlons). Estimate 3 000 verts.
- **Pier / jetty:** rows of timber posts (flutedColumn with 4 flutes, wood material) + planks (beveled boxes) + bollards. Estimate 1 500 verts.
- **Stone anchor:** lathe of an anchor profile (shank + arms + crown). Estimate 400 verts.
- **Sunken chariot:** beveled boxes (body, wheels as lathes) + spoked wheels (lathe with holes = annulus rings). Estimate 1 200 verts.
- **Oil-lamp pillar:** flutedColumn (r=0.12, h=2.5) + lamp (lathe of a small bowl + flame as a cone lathe). Estimate 600 verts.
- **Coral fan:** tubeAlongCurve of a branching curve (recursive, 3 levels) with radiusFn tapering; double-sided. Estimate 800 verts.

---

## 6. Instancing, LOD & batching

### 6.1 Archetype vs instance split

An **archetype** = one shared mesh (per LOD tier) + one material. An **instance** = a transform + tint + decay mask. Place many instances of the same archetype with one draw call.

Archetype IDs (stable strings): `col_fluted_06m`, `bevel_box_2m`, `kalasha_2m`, `oil_lamp`, `courtyard_house`, `merlon`, `coral_fan`, etc. The main agent maintains a registry `ArchetypeRegistry: Map<string, Mesh[]>` (index = LOD tier).

### 6.2 Per-instance data

Instance buffer (storage buffer, read in vertex shader via `@builtin(instance_index)`):

```
struct Instance {
  model: mat4x4<f32>,   // 64 bytes
  tint:  vec4<f32>,     // 16 bytes (multiplies vertex color)
  decay: f32,           // 0..1 coral/silt mask
  _pad:  vec3<f32>,     // 12 bytes -> total 96? 
}
```

Align to 16 bytes: total 64+16+4+12(pad) = **96 bytes** per instance. (Earlier I said 84 — use 96 for alignment; simpler and avoids padding bugs.) Instance count cap: desktop 80 000, mobile 36 000.

Transform: store full `mat4` (not TRS compressed) — simpler, and the vertex shader does `model * vec4(position,1)`. Compression to TRS + scale saves 48 bytes/instance but adds shader work; defer.

### 6.3 LOD tiers

| Tier | Distance (m) | Screen-space error | Segment multiplier | Triangle ratio vs L0 |
|---|---:|---:|---:|---:|
| L0 hero | ≤ 40 | < 2 px | 1.0 | 1.00 |
| L1 mid | 40–120 | < 6 px | 0.6 | 0.45 |
| L2 far | 120–300 | < 16 px | 0.35 | 0.18 |
| L3 impostor | > 300 | — | billboard | 0.02 (2 tris) |

Hysteresis: switch up (to higher detail) at `0.85 × threshold`, switch down at `1.15 × threshold`, evaluated per-instance with a 0.5 s cooldown to avoid popping. Per-instance LOD may differ within a batch → split the batch by tier (3 draw calls per archetype worst case, usually 1–2). Alternative: store all tiers in one buffer and use indirect draws — defer to v2.

Distance metric: distance from camera to instance bounding-sphere centre. Frustum culling first (sphere vs frustum planes) → skip LOD eval for culled instances.

### 6.4 Mobile budget

- Segments: multiply all `segs`/`radialSegments`/`sides` by 0.55, floor, min 6.
- Flutes: half count (min 4).
- Shikhara tiers: 5 instead of 7.
- MSAA off or 2×.
- Caustics: half resolution, half rate (update every 2nd frame).
- Instance cap 36 000; collision simplified (§8).
- Target 30 fps on mid-range mobile.

### 6.5 Batching & draw order

1. Sort opaque draw calls by (pipeline, material, archetype, LOD tier) to minimise state changes.
2. One vertex/index buffer per archetype (shared across instances of that tier).
3. Per-instance storage buffer per batch (or one global instance buffer with offsets).
4. Transparent (water, particles, glass) drawn last, back-to-front sorted by instance centre distance.
5. Frustum culling on CPU (sphere/AABB) before building instance lists; rebuild instance lists only when camera moves > 2 m or 10° (not every frame — use a "dirty" flag).
6. Occlusion heuristic for dense residential blocks: if a block's AABB is fully behind the sabha hall / temple AABB (coarse), skip its instances. Simple, cheap, good enough.

### 6.6 Determinism & seeded PRNG

All ruin variation and placement use a seeded PRNG (mulberry32 or splitmix32) with a documented seed per district. Save state stores instance IDs (archetype + index) and their transform/decay, not mesh data. PRNG state is reproducible: same seed → same city.

```js
function mulberry32(seed) {
  let a = seed >>> 0;
  return function() {
    a = (a + 0x6D2B79F5) >>> 0;
    let t = a;
    t = Math.imul(t ^ (t >>> 15), t | 1);
    t ^= t + Math.imul(t ^ (t >>> 7), t | 61);
    return ((t ^ (t >>> 14)) >>> 0) / 4294967296;
  };
}
```

---

## 7. Ruin & organic variation

Bounded rules so silhouettes survive:

- **Edge chipping:** on beveled edges, randomly remove 0–8 % of the corner vertices' bevel (set bevel=0 for that edge) — but only on archetypes tagged `ruinable`. Max 0.3 m chip.
- **Missing merlons:** delete 0–18 % of merlons (random, seeded). Never delete two adjacent merlons (keep at least one between gaps) to avoid collapse look.
- **Tilted blocks:** rotate individual blocks (merlons, loose stones, rubble) by 0–6° around Y and 0–4° around X/Z. Never tilt structural elements (columns, load-bearing walls) by more than 1.5°.
- **Collapsed spans:** for arcades, randomly remove 1–2 arches per 10 (replace with rubble pile = cluster of 5–15 small beveled boxes with random rotation).
- **Coral encrustation:** per-instance `decay` mask 0..1 drives a shader that blends stone → coral colour and adds normal-map barnacles above a threshold (decay > 0.4). Geometry unchanged (cheap).
- **Silt accumulation:** darken vertices below y = localFloor + 1.5 m by tinting `color` (vertex colour) — baked at generation, no runtime cost.
- **Cracks:** skip geometry cracks; rely on normal-map relief + colour. (Geometry cracks cost too many tris.)

Collision proxies are **not** affected by ruin variation (§8) — keep conservative.

---

## 8. Collision & navigation proxies

Separate low-poly meshes, generated from the **same parameters** (not from render meshes). Target ≤ 5 % of render tris per district.

- **AABB / OBB:** for each archetype instance, a box (min/max) in local space, transformed by instance model. Used for broad-phase.
- **Convex hull:** for irregular shapes (arches, bastions), a simplified convex hull of the render mesh's vertices decimated to ≤ 32 vertices. Used for narrow-phase.
- **Heightfield:** for terrain/sea floor, a 2D grid of heights (1 m resolution) for walk mode.
- **Camera capsule:** radius 0.4 m, height 1.7 m (walk) / 0.6 m (swim). Step-up height 0.4 m. Floor snapping: raycast down, snap to floor if within 0.6 m.
- **Swim clearance:** minimum 1.2 m vertical clearance between floor and ceiling for swim mode; below that, push camera up.
- **Generation:** each recipe exposes `buildCollision(params)` returning `{aabb, hull, heightfield}`. Reuse the recipe's dimensions, not its render mesh. Example: a fluted column's collision = a cylinder (12-seg) of radius `radius+0.1`, height `height`; no flutes.
- **Walk mode** (`F` toggle) only where collision is solid (citadel plateau, ghat steps, sabha interior). Else stay in swim.

---

## 9. Performance engineering

### 9.1 Targets

| Metric | Desktop | Mobile |
|---|---:|---:|
| Triangles (total) | ≤ 850 k | ≤ 385 k |
| Draw calls (opaque) | ≤ 350 | ≤ 220 |
| Instances | ≤ 80 000 | ≤ 36 000 |
| Vertex buffer memory | ≤ 64 MB | ≤ 29 MB |
| Index buffer memory | ≤ 12 MB | ≤ 5 MB |
| Instance buffer memory | ≤ 8 MB | ≤ 3.5 MB |
| Frame time | ≤ 16.7 ms | ≤ 33 ms |
| Per-frame allocations | 0 | 0 |

### 9.2 Memory estimate (desktop)

Vertices ≈ 850 000 tris × 3 / (avg 1.4 verts per tri after sharing) ≈ 1.8 M vertices × 64 B = 115 MB? That exceeds 64 MB. Reconcile: shared vertices across instances are NOT duplicated (instancing), so unique archetype vertices ≈ 120 k (sum of archetype verts across LOD0). Instances reuse them. So vertex buffer memory = 120 k × 64 B × 4 LOD tiers (worst) ≈ 30 MB. Plus terrain/sea floor (heightfield mesh, ~40 k verts) = 2.5 MB. Total ≤ 35 MB. Good. The 850 k tri figure is *expanded* instance count, not unique vertices.

### 9.3 Upload strategy

- Build all meshes once at load (async, in chunks of 50 ms to avoid blocking).
- Upload via `device.queue.writeBuffer` (or `writeBuffer` with typed array views) — one upload per buffer.
- No per-frame buffer writes except instance buffers (which update when camera moves / LOD changes; throttle to 4 Hz max for instance lists, 60 Hz for camera uniforms).
- Reuse typed arrays: one scratch `MeshBuilder` per archetype build; clear by resetting counts.

### 9.4 Pipeline variants

- `P_opaque` — depth write, back cull, MSAA.
- `P_double` — depth write, no cull, MSAA, normal-flip in fragment.
- `P_transparent` — depth read (no write), back cull, alpha blend, sorted.
- `P_instance` — same as opaque but with instance stepMode; one pipeline per (material, LOD tier) combination → ~8 materials × 4 tiers = 32 pipelines max, but realistically ~12 (most materials only use L0/L1).

---

## 10. Validation & unit-test plan

Dev-only (`DEV` flag). Run on every generated mesh before upload. Also a smoke-test scene: one of each archetype placed at origin, rendered, screenshot compared (manual).

`validateMesh(mesh)` pseudocode (see §3.7). Additional checks:

- **Manifoldness (closed archetypes):** every edge shared by exactly 2 triangles. For open meshes (walls, roofs), edges may have 1.
- **Bounds containment:** all vertices within `bounds.min/max` (with 1e-6 epsilon).
- **Instance overlap check:** for each district, pairwise AABB overlap of instances of the same collision layer must be < 5 % area (catches placement bugs).
- **Foundation depth:** every structure's lowest vertex y ≥ terrainHeight(x,z) - 0.1 (no floating).
- **Triangle budget:** per-district expanded tris ≤ table §1.3.
- **No NaN in instance transforms** (determinant of 3×3 part > 1e-6).

Smoke test: place one of each of the 11 recipes at origin with default params, validate, render frame, assert no validation errors and frame time < 33 ms.

---

## 11. Reference implementation snippets

### 11.1 `beveledBox`

```js
function beveledBox(B, w, h, d, bevel, segs = 1) {
  const hw = w/2, hh = h/2, hd = d/2;
  const c = Math.min(bevel, Math.min(w,h,d)/4);
  const s = Math.max(1, segs | 0);
  // Generate 6 faces. Each face is a (s+1)x(s+1) grid in its plane,
  // with corner vertices pulled inward by c along both in-plane axes,
  // and a bevel ramp in the third axis over s steps.
  // Face +X (normal +X): plane x=hw, in-plane (y,z), out-of-plane ramp x from hw-c to hw.
  function face(px, py, pz, nx, ny, nz, uAxis, vAxis, wAxis, sign) {
    // uAxis,vAxis = in-plane axes indices (0=x,1=y,2=z); wAxis = out-of-plane
    const axes = [[1,0,0],[0,1,0],[0,0,1]];
    for (let j = 0; j <= s; j++) {
      for (let i = 0; i <= s; i++) {
        const u = i / s, v = j / s;
        // in-plane coords from -1..+1 mapped to [-half+ c, +half - c] at centre,
        // with corners ramping
        let a = (u*2-1) * (hw - (uAxis===0?0:c)); // placeholder; see full impl
        // (Real implementation: compute per-axis inset based on whether |coord| > (half - c))
        const x = /* ... */;
        const idx = B.addVertex(x,y,z, nx,ny,nz, u, v, 1,1,1,1);
      }
    }
    // emit quads
    for (let j = 0; j < s; j++)
      for (let i = 0; i < s; i++) {
        const a = j*(s+1)+i, b = a+1, cc = a+(s+1), dd = cc+1;
        B.addQuad(a, b, dd, cc);
      }
  }
  // Six faces: +X,-X,+Y,-Y,+Z,-Z with appropriate axes.
  face(+1,0,0,  1,0,0, 1,2,0, +1);
  face(-1,0,0, -1,0,0, 1,2,0, -1);
  // ... (Y and Z faces analogous)
  // Edge strips and corner patches are generated by the same grid extending
  // into the bevel region; the grid above with per-axis inset handles them
  // because at u=0/1 the in-plane coord sits at ±(half) and the out-of-plane
  // coord ramps from (half-c) to half. See full reference for the exact inset.
  return B;
}
```

Note: the above is a sketch; the production version computes, for each in-plane axis coordinate, `coord = (2*u-1) * half` then if `|coord| > half - c` ramps the out-of-plane coordinate from `half - c` to `half` by `(|coord| - (half-c)) / c`. This yields a proper chamfer with no T-junctions. Keep `segs=1` for LOD1+.

### 11.2 `lathe`

```js
function lathe(B, profile, radialSegments, smooth = true) {
  // profile: Array<{r:number, y:number}>
  const P = profile.length;
  const segs = Math.max(6, radialSegments | 0);
  const first = [];
  for (let i = 0; i <= segs; i++) {
    const theta = (i / segs) * Math.PI * 2;
    const c = Math.cos(theta), s = Math.sin(theta);
    for (let j = 0; j < P; j++) {
      const r = profile[j].r, y = profile[j].y;
      // tangent in (r,y) plane for normal
      const jPrev = Math.max(0, j-1), jNext = Math.min(P-1, j+1);
      const dr = profile[jNext].r - profile[jPrev].r;
      const dy = profile[jNext].y - profile[jPrev].y;
      const nl = Math.hypot(dr, dy) || 1;
      // normal in (r,y): (dy, -dr) normalised
      const nr = dy / nl, ny = -dr / nl;
      const x = r * c, z = r * s;
      const nx = smooth ? nr * c : 0; // flat normal handled separately below
      const nz = smooth ? nr * s : 0;
      const nny = smooth ? ny : 0;
      const u = i / segs;
      const v = j / (P - 1);
      const idx = B.addVertex(x, y, z, nx, nny, nz, u, v, 1,1,1,1);
      if (i === 0) first.push(idx);
    }
  }
  // Seam: last column (i=segs) duplicates first column (i=0) already because theta=2π gives
  // same x,z as theta=0; normals identical. UV u=1 vs 0. Good.
  // Indices
  for (let i = 0; i < segs; i++) {
    for (let j = 0; j < P - 1; j++) {
      const a = i*P + j, b = i*P + (j+1);
      const c = (i+1)*P + j, d = (i+1)*P + (j+1);
      B.addQuad(a, c, d, b);
    }
  }
  if (!smooth) {
    // recompute flat normals per quad (overwrite vertex normals of the quad)
    // (omitted for brevity; call splitByCrease-like flat recompute)
  }
  return B;
}
```

### 11.3 `loft`

```js
function loft(B, rings) {
  // rings: Array<Array<{x,y,z}>>
  // Resample each ring to max vertex count via arc-length.
  const N = Math.max(...rings.map(r => r.length));
  const resampled = rings.map(ring => resampleRing(ring, N));
  for (let k = 0; k < resampled.length - 1; k++) {
    const A = resampled[k], C = resampled[k+1];
    for (let i = 0; i < N; i++) {
      const j = (i + 1) % N;
      const iA = k*N + i, jA = k*N + j;
      const iC = (k+1)*N + i, jC = (k+1)*N + j;
      // vertices already added? We add all vertices first.
    }
  }
  // Add all vertices first
  for (let k = 0; k < resampled.length; k++)
    for (let i = 0; i < N; i++) {
      const p = resampled[k][i];
      B.addVertex(p.x, p.y, p.z, 0,1,0, i/N, k/(resampled.length-1), 1,1,1,1);
    }
  // Then indices
  for (let k = 0; k < resampled.length - 1; k++)
    for (let i = 0; i < N; i++) {
      const j = (i+1)%N;
      const a = k*N+i, b = k*N+j, c = (k+1)*N+i, d = (k+1)*N+j;
      B.addQuad(a, b, d, c);
    }
  // Caps
  if (resampled.length >= 2) {
    const first = []; for (let i=0;i<N;i++) first.push(i);
    const last  = []; for (let i=0;i<N;i++) last.push((resampled.length-1)*N + i);
    B.addPolygon(first);          // bottom cap (ensure CCW from below -> reverse if needed)
    B.addPolygon(last.reverse()); // top cap
  }
  // Normals: run computeSmoothNormals or set analytical; default smooth tangential
  return B;
}

function resampleRing(ring, N) {
  // arc-length resample
  const n = ring.length;
  const cum = [0];
  for (let i = 1; i < n; i++) cum.push(cum[i-1] + dist(ring[i-1], ring[i]));
  cum.push(cum[n-1] + dist(ring[n-1], ring[0]));
  const total = cum[n];
  const out = [];
  for (let i = 0; i < N; i++) {
    const target = (i / N) * total;
    // find segment
    let seg = 0;
    while (seg < n && cum[seg+1] < target) seg++;
    const segLen = cum[seg+1]-cum[seg] || 1e-9;
    const t = (target - cum[seg]) / segLen;
    const a = ring[seg % n], b = ring[(seg+1) % n];
    out.push(lerp3(a,b,t));
  }
  return out;
}
```

### 11.4 `flutedColumn` (entasis + flute)

```js
function flutedColumn(B, radius, height, flutes, entasis, capitalType) {
  const H = height;
  const fluteDepth = radius * 0.12;
  const radialSegs = Math.max(8, flutes * 3);
  const heightSamples = Math.max(2, Math.ceil(H / 0.5));
  const profilePts = [];
  // Build profile as (r, y) pairs sampled angularly? Lathe needs a 2D (r,y) profile
  // revolved. Flutes require angular modulation, so we do NOT use lathe; we build
  // the shaft directly as a grid in (theta, y).
  const R = (t) => radius * (1 - 0.035*t + 0.02*t*t);   // entasis, t in [0,1]
  for (let yi = 0; yi <= heightSamples; yi++) {
    const t = yi / heightSamples;
    const y = t * H;
    const rBase = R(t);
    for (let i = 0; i <= radialSegs; i++) {
      const theta = (i / radialSegs) * Math.PI * 2;
      // flute modulation: semicircular notch
      const flute = (Math.cos(flutes * theta) + 1) * 0.5;   // 0 at notch centre, 1 at arris
      const r = rBase - fluteDepth * (1 - flute);            // notch cuts inward
      const x = r * Math.cos(theta), z = r * Math.sin(theta);
      // normal: radial + flute derivative
      const nx = Math.cos(theta), nz = Math.sin(theta);
      B.addVertex(x, y, z, nx, 0, nz, i/radialSegs, t, 1,1,1,1);
    }
  }
  // Indices
  for (let yi = 0; yi < heightSamples; yi++)
    for (let i = 0; i < radialSegs; i++) {
      const a = yi*(radialSegs+1)+i, b = a+1;
      const c = (yi+1)*(radialSegs+1)+i, d = c+1;
      B.addQuad(a, b, d, c);
    }
  // Seam column i=radialSegs duplicates i=0 (same theta=2π) — already handled by loop range.
  // Base & capital
  // base: plinth
  B.merge(buildPlinth(B_unused, radius*1.3, 0.4), /*transform at y=0*/);
  // capital
  if (capitalType === "bracket") buildBracketCapital(B, radius, H);
  else if (capitalType === "simple") buildSimpleCapital(B, radius, H);
  return B;
}
```

### 11.5 `archCurve`

```js
function archCurve(span, rise, type, segments) {
  const N = segments || Math.max(8, Math.ceil(span / 0.25));
  const pts = [];
  if (type === "circular") {
    // arc through (-span/2,0),(0,rise),(span/2,0)
    const R = (span*span + 4*rise*rise) / (8*rise);
    const cy = rise - R;   // centre y
    const halfAngle = Math.asin((span/2)/R);
    for (let i = 0; i <= N; i++) {
      const a = -halfAngle + (i/N)*(2*halfAngle);
      pts.push({ x: R*Math.sin(a), y: cy + R*Math.cos(a), z: 0 });
    }
  } else if (type === "pointed") {
    const apexAngle = Math.PI/2; // 90°
    // two arcs, each from base to apex
    const halfSpan = span/2;
    const R = (halfSpan*halfSpan + rise*rise) / (2*rise);
    // left arc centre
    const cL = { x: -halfSpan, y: rise - (R - halfSpan*halfSpan/(2*rise)) }? 
    // simpler: mirror circular with rise' = rise and span' = span but apex at top
    // Use two circular arcs meeting at apex with tangent continuity.
    const rArc = (halfSpan*halfSpan + rise*rise) / (2*rise);
    const centreL = { x: -halfSpan + rArc*Math.cos(Math.PI/2 - Math.atan2(rise,halfSpan)), 
                      y: 0 + rArc*Math.sin(Math.PI/2 - Math.atan2(rise,halfSpan)) };
    // (omitted: use numerical sampling along two arcs; see production code)
  } else if (type === "catenary") {
    // solve a: a*cosh(span/(2a)) - a = rise  (y at base = 0, apex y = rise)
    let a = rise > 0 ? span / (2*Math.acosh(1 + rise/span*2 || 1)) : span;
    for (let it = 0; it < 8; it++) {
      const x = span/2;
      const f = a*Math.cosh(x/a) - a - rise;
      const fp = Math.cosh(x/a) - 1 - (x/a)*Math.sinh(x/a);
      a -= f/fp;
    }
    for (let i = 0; i <= N; i++) {
      const x = -span/2 + (i/N)*span;
      pts.push({ x, y: a*Math.cosh(x/a) - a, z: 0 });
    }
  } else if (type === "ogee") {
    // lower concave arc + upper convex arc, tangent at inflection
    const r1 = rise * 0.6, r2 = rise * 0.4;
    // ... (combine two circular arcs)
  }
  return pts;
}
```

### 11.6 Crease splitting + tangent (already in §3.4, §3.5)

### 11.7 Instance buffer build

```js
function buildInstanceBuffer(instances) {
  // instances: Array<{model: Float32Array(16), tint: [4], decay: number}>
  const stride = 24; // floats: 16 mat4 + 4 tint + 1 decay + 3 pad
  const buf = new Float32Array(instances.length * stride);
  for (let i = 0; i < instances.length; i++) {
    const o = i * stride;
    buf.set(instances[i].model, o);
    buf.set(instances[i].tint, o + 16);
    buf[o + 20] = instances[i].decay;
    // pad o+21..o+23 = 0
  }
  return buf;
}
```

### 11.8 WGSL vertex input

```wgsl
struct VertexInput {
  @location(0) position: vec3<f32>,
  @location(1) normal:   vec3<f32>,
  @location(2) uv:       vec2<f32>,
  @location(3) tangent:  vec4<f32>,
  @location(4) color:    vec4<f32>,
};
struct InstanceInput {
  @location(5) m0: vec4<f32>,
  @location(6) m1: vec4<f32>,
  @location(7) m2: vec4<f32>,
  @location(8) m3: vec4<f32>,
  @location(9) tint: vec4<f32>,
  @location(10) decay: f32,
};
struct VertexOutput {
  @builtin(position) clipPos: vec4<f32>,
  @location(0) worldPos: vec3<f32>,
  @location(1) normal: vec3<f32>,
  @location(2) uv: vec2<f32>,
  @location(3) tangent: vec4<f32>,
  @location(4) color: vec4<f32>,
  @location(5) decay: f32,
};

@vertex
fn vs_main(v: VertexInput, inst: InstanceInput) -> VertexOutput {
  let M = mat4x4<f32>(inst.m0, inst.m1, inst.m2, inst.m3);
  var out: VertexOutput;
  let worldPos = (M * vec4<f32>(v.position, 1.0)).xyz;
  out.clipPos = camera.viewProj * vec4<f32>(worldPos, 1.0);
  // normal matrix = transpose(inverse(mat3(M)))
  let nMat = transpose(mat3x3<f32>(inst.m0.xyz, inst.m1.xyz, inst.m2.xyz));
  out.normal = normalize(nMat * v.normal);
  out.tangent = vec4<f32>(normalize(nMat * v.tangent.xyz), v.tangent.w);
  out.uv = v.uv;
  out.worldPos = worldPos;
  out.color = v.color * inst.tint;
  out.decay = inst.decay;
  return out;
}
```

---

## 12. Handoff checklist (ordered by implementation risk)

1. Implement `MeshBuilder` + typed-array growth + `finalize()` first; validate with a single cube.
2. Implement `beveledBox` and verify 48 split vertices + hard normals render with crisp edges.
3. Implement `lathe` with seam duplication; test kalasha and cylinder — no lighting seam.
4. Implement `flutedColumn` with entasis; verify silhouette reads as fluted, not smooth cylinder.
5. Implement `loft` + `archCurve`; test tapered shikhara and torana — no straight-cone look.
6. Implement `extrudedPolygon`, `steppedPyramid`, `steppedGhat`; test ghat steps — no z-fighting.
7. Implement `mouldingStack`, `barrelVaultRoof`; test gopura tiers.
8. Implement `tubeAlongCurve`; test torana arch and chains.
9. Implement split-vertex normals (`splitByCrease`) and `computeSmoothNormals`; run validation.
10. Implement tangent generation; verify normal-mapped materials don't swim.
11. Implement instance buffer + `drawIndexedInstanced`; test 10 000 columns at 60 fps.
12. Implement LOD tiers + hysteresis; verify no popping during fly-through.
13. Implement frustum + distance culling; verify draw-call reduction.
14. Implement ruin variation (bounded) + coral decay mask; verify silhouettes survive.
15. Implement collision proxies + walk mode; verify no camera clipping.

---

## Appendix A — Noise (hash-based, no external lib)

For procedural placement jitter and coral masks, use a 3D value noise based on integer hashing (works in both JS and WGSL):

```js
function hash3(x, y, z) {
  let h = (x * 73856093) ^ (y * 19349663) ^ (z * 83492791);
  h = (h ^ (h >>> 13)) * 1274126177;
  return (h ^ (h >>> 16)) >>> 0;
}
function noise3(x, y, z) {
  const ix = Math.floor(x), iy = Math.floor(y), iz = Math.floor(z);
  const fx = x - ix, fy = y - iy, fz = z - iz;
  // trilinear interp of hashed corners
  function h(dx,dy,dz){ return hash3(ix+dx, iy+dy, iz+dz) / 4294967296; }
  const c000=h(0,0,0), c100=h(1,0,0), c010=h(0,1,0), c110=h(1,1,0);
  const c001=h(0,0,1), c101=h(1,0,1), c011=h(0,1,1), c111=h(1,1,1);
  const ux = fx*fx*(3-2*fx), uy = fy*fy*(3-2*fy), uz = fz*fz*(3-2*fz);
  return lerp(lerp(lerp(c000,c100,ux), lerp(c010,c110,ux), uy),
              lerp(lerp(c001,c101,ux), lerp(c011,c111,ux), uy), uz);
}
```

WGSL equivalent uses `u32` hashing with the same constants.

---

## Appendix B — Per-district archetype instance counts (estimate)

| District | Columns | Merlons | Houses | Lamps | Coral fans | Total instances |
|---|---:|---:|---:|---:|---:|---:|
| citadel | 48 | 40 | 0 | 12 | 20 | ~120 |
| temple | 16 | 60 | 0 | 24 | 15 | ~115 |
| harbor | 8 | 80 | 0 | 40 | 60 | ~188 + 200 piers |
| ghats | 12 | 0 | 0 | 80 | 30 | ~122 |
| guilds | 36 | 30 | 12 | 16 | 25 | ~119 |
| residential | 0 | 50 | 180 | 40 | 40 | ~310 |
| sea wall | 0 | 2 400 | 0 | 0 | 0 | ~2 400 |
| wilds | 0 | 0 | 0 | 0 | 600 | ~600 |
| **Total** | | | | | | **≈ 4 000** |

Note: merlons on the sea wall are the dominant instance count; they share one archetype and one draw call (instanced), so draw calls stay low. Total instances well within the 80 000 cap.

---

*End of spec.*