# Submerged Swarna-Dwaraka — Masterplan (Phase 1)

**Owner:** Sub-Agent 2 (Historical, Mythological & Hypothetical Dwaraka Masterplanner)
**Companion to:** `docs/00-project-brief.md` (canonical frame). This document refines district centres by ≤20 m and adds all spatial data the procedural geometry agent needs. It does **not** contradict district IDs, order, controls, or the world frame.

---

## 1. Design thesis — "Submerged Swarna-Dwaraka"

- **Fantasy premise:** Swarna-Dwaraka ("Golden Dwaraka") was a planned maritime capital of the Yadava sea-kings, raised on a limestone plateau at the mouth of the Gomati. In a single cataclysm (storm-surge + subsidence) it sank intact: streets, temples, palaces and quays now stand in 30–60 m of clear green water, lit by caustics and bioluminescent coral. The player is a diver-swimmer exploring a frozen moment of grandeur, not a ruin field.
- **Tone:** Awe, elegy, invitation. Monumental but legible; every district reads as a *city*, not a dungeon. No horror, no jump scares, no decay beyond silt and coral.
- **Visual pillars:**
  1. **Golden sandstone + dark basalt + white marble** against deep teal water; gold leaf accents survive as emissive seams.
  2. **Silhouette-first architecture:** tapered shikharas, tiered gopura roofs, curved toranas, fluted columns, moulded plinths, corbelled eaves — never box stacks.
  3. **Processional legibility:** a N–S royal axis and an E–W water axis cross at the citadel; the player always knows which way is "up" (toward the citadel) by the shikhara beacon.
  4. **Depth stratification:** shallower = royal/sacred (citadel, temple), deeper = commerce/maritime (harbor, ghats), deepest = wilds beyond the wall. Depth = narrative weight.
  5. **Bioluminescent handwriting:** coral/fungi glow in district colours (gold citadel, amber temple, cyan harbor, aqua ghats, brass guilds, violet residential) so districts are identifiable at 80 m.
  6. **Instanced density:** 400+ m draw distance achieved by repeating archetypes (houses, columns, lamps, bastions) in batches, not unique meshes.
  7. **Zero external assets:** every form is a parametric primitive set (cylinders, boxes, cones, spline extrusions, lathe profiles).
  8. **Performance budget:** 60 fps desktop / 30–60 fps mobile; ≤ 12 draw batches per district view; LOD at 60/140/260 m.
- **Historical vs. mythic ratio:** ~35 % grounded (Dwaraka archaeology, Nagara/Maru-Gurjara/Dravidian idioms, stepwells, anchors, jetty blocks), ~65 % invented (golden city scale, single cataclysm, intact submerged streets, bioluminescent overgrowth, six-district plan). All invented elements are labelled "speculative" in §2.

---

## 2. Historical & mythological grounding

Sources: *Mahabharata*, *Harivamsa*, *Bhagavata Purana*, marine archaeology off Dwarka (S.R. Rao, ASI/NIO), Dwarkadhish Temple (Wikipedia/ASI), Modhera Surya Kund, Rani ki Vav, *Periplus of the Erythraean Sea*.

| Element | Source | Confidence | How the build reimagines it |
|---|---|---|---|
| City name "Dvārakā" = "city of gates" | Mahabharata, Harivamsa (etymology) | Attested (text) | City has 8 named torana gates; district fast-travel pips keyed to gates |
| Fortified coastal city with broad avenues, markets, residential quarters | Mahabharata, Harivamsa | Attested (text) | Six-district plan with processional avenues; speculative layout |
| Krishna migrates from Mathura, reclaims 12 yojanas from sea | Bhagavata Purana, Mahabharata | Mythic | "Reclaimed plateau" narrative; central plateau = reclaimed land |
| Gomati river channel through the city into the sea | Geography (modern Dwarka) | Attested | Gomati channel enters NW, runs S through ghats into harbor |
| Submerged stone jetty blocks (semicircular/rectangular) | ASI/NIO marine archaeology | Attested | Harbor quays use semicircular + rectangular block typology |
| Triangular three-holed stone anchors (basalt/sandstone/limestone) | ASI/NIO | Attested | 14 stone anchors placed in harbor, instanced archetype |
| Coastal erosion / subsidence as destruction cause | ASI interpretation | Attested (hypothesis) | Single cataclysm narrative; silt drapes, tilted structures |
| Settlements 2nd millennium BCE – 1st century BCE | ASI excavations | Attested | "Ancient stratum" dressing on citadel podium; speculative dates in lore |
| Bet Dwarka = old port, Late Harappan (1570 BCE TL) | ASI, Bet Dwarka | Attested | Guilds district carries "Bet Dwarka trade-guild" lore |
| Levantine trade (Periplus "Baraca") | Periplus, Ptolemy | Attested (probable) | Harbor has Levantine amphorae props, foreign coins |
| Dwarkadhish Temple 72 pillars, 78 m spire (modern) | Wikipedia/ASI | Attested (modern temple) | Temple district borrows pillar count (72) and spire ratio; height scaled to 38 m for gameplay |
| Rukmini Devi Temple (12th c., carved narathara/gajathara) | Wikipedia | Attested | Residential shrines use narathara/gajathara base panels |
| Nageshvara Jyotirlinga (Shiva) | Puranic | Mythic/textual | Small Shiva shrine at ghats (speculative placement) |
| Modhera Surya Kund (stepped reservoir) | ASI, Gujarat | Attested | Ghats kunda is a submerged Modhera-type stepwell |
| Rani ki Vav (stepwell) | UNESCO/ASI | Attested | Stepwell archetype for ghats kunda |
| Maru-Gurjara / Nagara: rekha-prasada shikhara, amalaka, kirti-torana | Architectural canon | Attested | Temple district primary idiom |
| Dravidian gopura (tiered barrel-vault) | Architectural canon | Attested | Temple district secondary gateways |
| Gupta-era oil-lamp pillar | Speculative (lamp posts attested generally) | Low | Lamp pillars in all districts (speculative form) |
| "Golden city" / Swarna-Dwaraka | Puranic epithet | Mythic | Gold-leaf emissive seams, golden sandstone, "Swarna" naming |
| Kusasthali (pre-Dwaraka name) | Mahabharata | Textual | Northern citadel terrace called "Kusasthali Court" |
| Revata / Raivata (Krishna's father-in-law) | Puranic | Textual | Harbor lighthouse named "Revata Light" |
| Single cataclysm sinking | Invented | Speculative | Core fantasy; drives intact ruins + silt |
| Bioluminescent coral overgrowth | Invented | Speculative | Atmosphere/visual identity |
| Six-district plan with these IDs | Invented (brief) | Speculative | Canonical contract |

---

## 3. City-scale plan

### 3.1 Top-down ASCII map (metres; +X east, +Z south; origin centre)

```
                      N (-Z)
   z=-220  +--------------------------------------------------+
           |  NW reef        CITADEL (0,-150)       NE reef    |
   z=-160  |   .---Kusasthali terrace---.  TEMPLE (+155,-105) |
           |  |  sabha  shikhara beacon  |   gopura gate      |
   z=-100  |  +--------------------------+                    |
           |        GOMATI CHANNEL (NW->S)                     |
   z=-40   |   GUILDS(-35,+45)   RESIDENTIAL(+150,+75)        |
           |   bazaar arcade     courtyard lanes               |
   z=0     |  GHATS(-175,+15)  sea-wall ring x=±260            |
           |  stepped kunda    bastions every ~60m             |
   z=+80   |                                                   |
   z=+160  |  (wall ends) harbor mouth begins                  |
   z=+230  |  HARBOR (0,+230): quays, piers, torana gate,      |
           |  lighthouse "Revata Light", sunken galley          |
   z=+330  |  abyssal drop to y=-95; open ocean / coral wilds  |
   E(+X)   +--------------------------------------------------+
           x=-260 ........................................ +260
```

### 3.2 Urban armature

- **Royal axis (N–S):** citadel (0,-150) → temple (155,-105) approach → guilds/residential → harbor (0,+230). Processional avenue width 18 m, paved limestone.
- **Water axis (E–W):** ghats (-175,+15) → guilds (-35,+45) → residential (+150,+75); Gomati crosses at ghats.
- **Gomati channel:** 18 m wide, depth -46, from (-200,-180) curving through ghats to harbor (0,+200). Banks lined with ghats steps.
- **Ring road:** 8 m wide, follows sea-wall inner face at ~12 m setback; connects all six districts.
- **Defensive perimeter:** sea-wall ring x=-260..+260, z=-220..+165; 6 m tall, 4 m thick; bastion every 60 m (16 bastions); 4 watchtowers at corners; harbor mouth at z=+230 guarded by chained torana water-gate between two breakwater piers.

### 3.3 District polygons / bounding boxes

| ID | Centre (x,z) | Bounding box (x min..max, z min..max) | Floor y | Area (m²) | Role |
|---|---|---|---|---|---|
| citadel | (0, -150) | -70..+70, -190..-110 | -34 | 11 200 | Royal palace, sabha, private ghat |
| temple | (+155, -105) | +115..+195, -145..-65 | -40 | 6 400 | Shikhara, gopura, mandapas, dhwaja stambha |
| harbor | (0, +230) | -90..+90, +180..+330 | -50 | 13 500 | Quays, piers, lighthouse, torana gate, wreck |
| ghats | (-175, +15) | -215..-135, -25..+55 | -36→-52 | 6 400 | Descending ghats, kunda, shrines |
| guilds | (-35, +45) | -75..+5, +5..+85 | -42 | 6 400 | Guild halls, bazaar, bridges, courtyards |
| residential | (+150, +75) | +110..+190, +35..+115 | -38 | 6 400 | Courtyard houses, lanes, wells, bastions |

Sea-wall ring bbox: x=-260..+260, z=-220..+165 (area ~216 400 m² enclosed, of which ~40 % built).

### 3.4 Sightline matrix (from each district spawn)

| From | Sees (landmark beacons) |
|---|---|
| citadel | Temple shikhara (SE, 190 m), guilds bazaar roof (S, 200 m), harbor lighthouse (S, 380 m), ghats kunda rim (SW, 200 m), residential bastion (SE, 220 m), sea-wall ring |
| temple | Citadel shikhara (NW), residential lanes (S), guilds arcade (W), harbor mouth (SW), ghats kunda (W) |
| harbor | Citadel/temple beacons (N), sea-wall south bastions (N), sunken galley (W), Revata lighthouse (centre), torana gate (N) |
| ghats | Citadel (NE), temple (E), guilds (E), residential (SE), harbor (S), Gomati channel |
| guilds | Citadel (N), temple (NE), residential (E), ghats (W), harbor (S) |
| residential | Temple (N), citadel (NW), guilds (W), harbor (S), sea-wall E bastions |

---

## 4. Terrain & bathymetry

### 4.1 Heightfield zones (control points; bilinear/Perlin blend between)

| Zone | x range | z range | base y | variation | notes |
|---|---|---|---|---|---|
| Citadel plateau | -90..90 | -190..-100 | -34 | ±1.5 | raised royal plateau |
| Temple plateau | +110..+200 | -150..-60 | -40 | ±1.0 | secondary plateau |
| Guilds terrace | -80..+10 | +0..+90 | -42 | ±1.0 | gentle slope S |
| Residential terrace | +100..+200 | +30..+120 | -38 | ±1.5 | lane terraces |
| Ghats terrace | -220..-130 | -30..+60 | -36 | ±2.0 | descends to channel |
| Harbor apron | -90..+90 | +170..+300 | -50 | ±1.5 | quay level |
| Abyssal drop | -120..+120 | +180..+330 | -50→-95 | ±3.0 | steep south slope |
| NW reef mound | -230..-180 | -210..-160 | -30 | +4.0 mound | coral reef |
| NE reef mound | +180..+230 | -210..-160 | -30 | +4.0 mound | coral reef |
| SW reef mound | -230..-180 | +100..+160 | -44 | +3.0 mound | reef |
| SE reef mound | +180..+230 | +100..+160 | -44 | +3.0 mound | reef |
| Gomati channel | polyline | polyline | -46 | ±0.5 | 18 m wide, cut into floor |
| Silt basins | ghats SE, harbor W | — | -46..-52 | -2 extra | fine sediment pockets |

### 4.2 Gomati channel polyline (centreline, width 18 m)

(-200,-180) → (-170,-120) → (-150,-60) → (-120,-10) → (-80,+40) → (-40,+120) → (0,+200). Banks have stepped ghats every 40 m on the west bank.

### 4.3 Environmental parameters per district

| District | Floor y | Water depth (m) | Current (m/s) | Visibility (m) | Silt level | Caustic intensity |
|---|---|---|---|---|---|---|
| citadel | -34 | 38 | 0.15 (weak) | 22 | low | high (shallow) |
| temple | -40 | 44 | 0.20 | 20 | low | high |
| harbor | -50 (-60 channel) | 54–64 | 0.45 (strong) | 12 | high | medium |
| ghats | -36→-52 | 40–56 | 0.30 | 10 (silt) | very high | medium |
| guilds | -42 | 46 | 0.25 | 18 | medium | medium-high |
| residential | -38 | 42 | 0.20 | 20 | low-medium | high |

Current direction: NW→SE (Gomati outflow) in channel and harbor; weak E→W eddy along north wall. Visibility in metres (linear fog). Silt = suspended particulate density.

---

## 5. District chapters

### 5.1 CITADEL — Swarna Dwaraka Royal Citadel & Sabha Hall

**Narrative.** The royal quarter crowns the highest plateau, north of the city, facing south toward the harbor and the sea. Here the Yadava court convened in a 72-pillared sabha hall raised on a stepped podium; private ghats descend to the Gomati on the west. The cataclysm left the citadel tilted 2° east but intact, its golden sandstone still catching caustic light. It is the navigational heart of the city: the shikhara of the sabha pavilion carries the master beacon.

**Lore fragments (HUD toasts/codex):**
- "Kusasthali Court — where the sea-kings sat above the tide."
- "The 72-pillared Sabha: each pillar a yojana of reclaimed land."
- "Private ghat of the Yadavas — steps that end in green water."

**Urban role / emotional beat:** Crown / awe. First impression of scale; the player should feel small and reverent.

**Layout table (centre x,z; footprint w×d m; base y; total height m; rotation deg; material; LOD class):**

| # | Structure | Type | Centre (x,z) | Footprint | Base y | Height | Rot | Material | Class |
|---|---|---|---|---|---|---|---|---|---|
| C1 | Sabha Hall (audience) | hero hall | (0,-150) | 40×28 | -34 | 14 | 0 | golden sandstone + white marble | unique |
| C2 | Royal podium / jagati | plinth | (0,-150) | 52×40 | -38 | 4 | 0 | dark basalt | unique |
| C3 | Throne pavilion | pavilion | (0,-138) | 12×12 | -30 | 9 | 0 | white marble + gold leaf | unique |
| C4 | Kusasthali terrace | terrace | (0,-170) | 60×24 | -32 | 2 | 0 | golden sandstone | unique |
| C5 | Private ghat (west) | stepped ghat | (-40,-150) | 24×12 | -34→-46 | 12 (depth) | 90 | basalt + sandstone | unique |
| C6 | Royal well | well | (28,-162) | 4×4 | -34 | -18 (depth) | 0 | stone | unique |
| C7 | Dhwaja stambha (flagpole) | pillar | (0,-126) | 1.2×1.2 | -30 | 18 | 0 | bronze + gold | unique |
| C8 | Bastion NW | bastion | (-62,-186) | 8×8 | -34 | 10 | 0 | basalt | instanced (BAS) |
| C9 | Bastion NE | bastion | (+62,-186) | 8×8 | -34 | 10 | 0 | basalt | instanced (BAS) |
| C10 | Bastion SW | bastion | (-62,-114) | 8×8 | -34 | 10 | 0 | basalt | instanced (BAS) |
| C11 | Bastion SE | bastion | (+62,-114) | 8×8 | -34 | 10 | 0 | basalt | instanced (BAS) |
| C12 | Oil-lamp pillars (colonnade) | lamp | row | 0.4×0.4 | -30 | 3.5 | 0 | bronze | instanced (LMP) ×24 |
| C13 | Fluted columns (sabha) | column | grid | 0.9×0.9 | -30 | 6.5 | 0 | sandstone | instanced (COL) ×72 |

Column grid C13: 8 columns along X (-28,-21,-14,-7,+7,+14,+21,+28) × 9 rows along Z (-164,-157,-150,-143,-136) = 72? Actually 8×9=72. Use 8×9 grid centred at (0,-150), spacing 7 m, starting z=-164. Good.

**Hero silhouette & camera reveal:** Fast-travel spawn (-6, -28, -120) (x,y,z), look-at target (0, -26, -150). Reveals sabha hall front and 72-column colonnade.

**Architectural detail:**
- Jagati: 3 moulded steps (each 0.35 m high, 0.5 m tread), basalt, chamfered top edge.
- Sabha walls: 1.2 m thick sandstone; fluted pilasters every 3.5 m; jali (perforated stone screen) upper band 1.5 m high.
- Columns: fluted shaft 16 flutes, diameter 0.9 m, height 6.5 m (shaft 5.6 + base 0.4 + capital 0.5); bracket capital with curved corbel; lintel 0.6 m deep.
- Eaves: corbelled stone, 3 tiers, 0.4 m projection each.
- Roof: flat with parapet (0.8 m) and central shikhara pavilion (C3) 9 m.
- Finial: bronze kalasha 1.2 m + trident 1.5 m on Dhwaja stambha.

**Props:** sunken chariot (1, near private ghat), 4 stone anchors (basalt, 3-holed), oil-lamp pillars ×24, bronze bells ×6 (hanging from eaves), coral overgrowth on lower 2 m of walls, fish shoals, silt drifts in ghat steps, inscription slabs ×3, pottery shards, gold coins (scattered).

**Collision / no-go:** podium top walkable (y=-30); interior sabha floor walkable (y=-30); column footprints no-go (radius 0.6 m); well shaft no-go (radius 2 m, vertical drop); ghat steps walkable but slippery (no special physics, just geometry); bastion interiors solid.

**Sightlines/beacons:** Master beacon on Dhwaja stambha (0,-12, -150? height: base -30 + 18 = -12) blinks gold; visible 400 m. Neighbouring: temple shikhara (SE), guilds (S).

---

### 5.2 TEMPLE — Sri Krishna Temple Complex & Mandapas

**Narrative.** East of the citadel, on its own plateau, stands the Mahamandira: a 20-tier curvilinear Nagara shikhara rising 38 m, ringed by urushringa turrets, fronted by a pillared ranga-mandapa and framed by a freestanding kirti-torana. A Dravidian gopura guards the south gate. The temple is the spiritual axis of the city; its golden spire carries the brightest beacon after the citadel's.

**Lore fragments:**
- "Mahamandira — 20 tiers, one for each yojana reclaimed."
- "Kirti-torana: the gate of victory over the sea."
- "Ranga-mandapa: where the city danced before it sank."

**Urban role / emotional beat:** Sacred awe / verticality. The player looks up; the shikhara is the city's tallest single silhouette.

**Layout table:**

| # | Structure | Type | Centre (x,z) | Footprint | Base y | Height | Rot | Material | Class |
|---|---|---|---|---|---|---|---|---|---|
| T1 | Mahamandira shikhara | hero temple | (+155,-105) | 24×24 | -40 | 38 | 0 | golden sandstone | unique |
| T2 | Sanctum (garbhagriha) | sanctum | (+155,-105) | 8×8 | -36 | 6 | 0 | dark stone + gold | unique |
| T3 | Ranga-mandapa | mandapa | (+155,-88) | 20×16 | -36 | 8 | 0 | sandstone | unique |
| T4 | Kirti-torana | torana | (+155,-76) | 12×4 | -36 | 14 | 0 | sandstone | unique |
| T5 | Dravidian gopura (south gate) | gopura | (+155,-128) | 18×8 | -40 | 26 | 0 | granite + stucco | unique |
| T6 | Dhwaja stambha | pillar | (+155,-70) | 1.0×1.0 | -36 | 16 | 0 | bronze + gold | unique |
| T7 | Urushringa turrets | turret | ring (4) | 3×3 | -36 | 12 | — | sandstone | instanced (TUR) ×4 |
| T8 | Mandapa columns | column | grid | 0.8×0.8 | -36 | 5.5 | 0 | sandstone | instanced (COL) ×48 |
| T9 | Subsidiary shrines (Rukmini, Samudra) | shrine | (+130,-105),(+180,-105) | 6×6 | -40 | 7 | 0/0 | sandstone | unique ×2 |
| T10 | Stepped kunda (small) | kunda | (+155,-135) | 10×10 | -40→-50 | 10 (depth) | 0 | stone | unique |
| T11 | Oil-lamp pillars | lamp | row | 0.4×0.4 | -36 | 3.5 | 0 | bronze | instanced (LMP) ×16 |
| T12 | Bastion (temple corner) | bastion | (+115,-145),(+195,-145),(+115,-65),(+195,-65) | 8×8 | -40 | 10 | 0 | basalt | instanced (BAS) ×4 |

Urushringa turrets T7: 4 turrets at cardinal offsets 14 m from centre, height 12 m, base at shikhara tier 3.

**Hero silhouette & camera reveal:** spawn (+185, -34, -75), look-at (+155, -22, -105). Reveals shikhara + gopura + torana in one frame.

**Architectural detail:**
- Shikhara: rekha-prasada curvilinear profile, 20 tiers; each tier height decreases by ratio 0.92 (bottom tier 2.0 m → top 0.5 m); horizontal ribs (bhumi-amalaka) at each tier; vertical ribs (ratha) × 8.
- Amalaka: fluted disc, dia 4.0 m, height 1.5 m, at top of shikhara.
- Kalasha: copper/gold, height 2.0 m, on amalaka.
- Sanctum walls: 1.0 m thick, dark grey stone, gold-leaf doorframe (3.0 m high).
- Ranga-mandapa: 6×8 column grid, flat roof with parapet, carved brackets.
- Kirti-torana: two pillars 14 m high, curved arch between, decorated with scrollwork and makara (sea-creature) motifs.
- Gopura: 7 tiers, each 3.5 m, barrel-vault (shala) roof on top tier, kalasha row (9 kalashas).
- Jagati: 5 steps (each 0.3 m) around shikhara base.

**Props:** broken toranas ×2, coral overgrowth on lower 3 m, oil-lamp pillars ×16, bronze bells ×8, inscriptions, pottery, fish, silt drifts, sunken chariot (1, near gopura).

**Collision:** sanctum interior walkable (y=-36); mandapa floor walkable; gopura passage walkable (3.0 m wide); kunda steps walkable but deep; turret interiors solid; column footprints no-go.

**Sightlines/beacons:** Shikhara beacon (gold, at (-12,-105)? height -40+38=-2) visible 500 m; gopura kalashas glow amber. Neighbours: citadel (NW), residential (S), guilds (W).

---

### 5.3 HARBOR — Outer Maritime Harbor, Lighthouse Piers & Torana Water-Gates

**Narrative.** The southern sea-gate opens onto the fortified outer harbor: semicircular basalt jetties, mooring bollards, massive three-holed stone anchors, and a chained torana water-gate between two breakwater piers. A tilted ancient trade galley rests on the harbor floor, its ribs sheltering fish. The Revata lighthouse marks the mouth. This is the deepest, busiest, most current-swept district.

**Lore fragments:**
- "Revata Light — the lamp that guided the Levant traders home."
- "Chained torana: the gate that closed the sea."
- "The spice-ship that never cleared the reef."

**Urban role / emotional beat:** Maritime grandeur / depth. Open space, long sightlines, wreck as focal point.

**Layout table:**

| # | Structure | Type | Centre (x,z) | Footprint | Base y | Height | Rot | Material | Class |
|---|---|---|---|---|---|---|---|---|---|
| H1 | Torana water-gate | torana gate | (0,+185) | 24×6 | -50 | 16 | 0 | basalt | unique |
| H2 | Breakwater pier (E) | pier | (+40,+200) | 50×8 | -50 | 2 | 0 | basalt | unique |
| H3 | Breakwater pier (W) | pier | (-40,+200) | 50×8 | -50 | 2 | 0 | basalt | unique |
| H4 | Revata lighthouse | lighthouse | (0,+260) | 5×5 | -50 | 18 | 0 | white stone + bronze | unique |
| H5 | Quay (E) | quay | (+60,+230) | 60×10 | -50 | 2 | 0 | sandstone | unique |
| H6 | Quay (W) | quay | (-60,+230) | 60×10 | -50 | 2 | 0 | sandstone | unique |
| H7 | Sunken trade galley | wreck | (-20,+245) | 30×8 | -52 | 6 (tilted) | 12° | teak + iron | unique |
| H8 | Stone anchors | anchor | scattered 14 | 2.4×1.2 | -50 | 1.2 | various | basalt/sandstone | instanced (ANC) ×14 |
| H9 | Mooring bollards | bollard | row | 0.6×0.6 | -50 | 1.0 | 0 | stone | instanced (BOL) ×40 |
| H10 | Jetty (semicircular) | jetty | (+70,+190) | 24×6 | -50 | 1.5 | 0 | basalt | unique |
| H11 | Jetty (semicircular) | jetty | (-70,+190) | 24×6 | -50 | 1.5 | 0 | basalt | unique |
| H12 | Harbor bastions | bastion | (±80,+170) | 8×8 | -50 | 12 | 0 | basalt | instanced (BAS) ×4 |
| H13 | Lighthouse keeper's hut | hut | (+12,+255) | 5×5 | -50 | 4 | 0 | stone | unique |
| H14 | Oil-lamp pillars (quay) | lamp | row | 0.4×0.4 | -50 | 3.5 | 0 | bronze | instanced (LMP) ×20 |
| H15 | Chain links (gate) | chain | (0,+185) | 24×1 | -48 | 0.4 | 0 | iron | unique |

**Hero silhouette & camera reveal:** spawn (0, -44, +195), look-at (0, -46, +230). Reveals torana gate + lighthouse + quays.

**Architectural detail:**
- Torana gate: two 16 m pillars, curved arch, heavy iron-bound wooden gate (now broken, half-open), chains (0.15 m links) draped.
- Piers: rectangular basalt blocks (1.5×1.0×0.8 m) stacked, 2 m above apron, chamfered edges.
- Lighthouse: tapered cylinder dia 5.0→3.5 m, 18 m tall, bronze lantern room with 8 glass panes (emissive), copper dome.
- Quays: 1.5 m high curb, mooring rings every 5 m.
- Jetty: semicircular plan, 24 m diameter, basalt blocks, 1.5 m high.
- Anchors: triangular 3-holed, 2.4 m long, 1.2 m wide, 1.2 m tall; hole dia 0.35 m.
- Galley: 30 m long, 8 m beam, tilted 12° port, broken masts (2 stumps 4 m), exposed ribs, cargo amphorae spilled.

**Props:** amphorae ×60 (instanced), fish shoals, coral on anchors, kelp on wreck, silt drifts, foreign coins, Levantine pottery, mooring ropes (degraded).

**Collision:** pier/quay tops walkable (y=-48); lighthouse interior stair walkable (spiral, 0.8 m wide); wreck exterior walkable on deck (tilted); anchor footprints no-go; gate passage 6 m wide walkable; chain no-go.

**Sightlines/beacons:** Revata lighthouse beacon (white, rotating, at y=-32) visible 600 m; torana gate lit amber. Neighbours: guilds (N), residential (NE), citadel/temple (N, far).

---

### 5.4 GHATS — Stepped Gomati Ghats & Sacred Tanks

**Narrative.** Where the Gomati meets the city, the west bank descends in long flights of steps to the water, punctuated by shrines to Samudra, Saraswati, and Lakshmi. A deep stepped kunda (Modhera/Rani-ki-Vav type) descends 18 m to a glowing aquamarine basin. The water here is silty and slow; bioluminescent lotuses drift in the kunda. This is the most intimate, vertical, contemplative district.

**Lore fragments:**
- "Gomati Ghat — where the river met the sea and the city prayed."
- "Kunda of the lotuses: 18 m down, the water still glows."
- "Samudra Narayana — the sea-god's shrine at the confluence."

**Urban role / emotional beat:** Sacred intimacy / vertical descent. The player descends; the kunda is a well of light.

**Layout table:**

| # | Structure | Type | Centre (x,z) | Footprint | Base y | Height | Rot | Material | Class |
|---|---|---|---|---|---|---|---|---|---|
| G1 | Main ghat flight | stepped ghat | (-175,+15) | 24×12 | -36→-48 | 12 (depth) | 0 | basalt + sandstone | unique |
| G2 | Gomati channel bank (E) | bank wall | (-160,+15) | 40×2 | -46 | 4 | 0 | stone | unique |
| G3 | Kunda (stepwell) | kunda | (-195,-5) | 20×20 | -36→-54 | 18 (depth) | 0 | sandstone | unique |
| G4 | Samudra Narayana shrine | shrine | (-165,+30) | 6×6 | -36 | 7 | 0 | sandstone | unique |
| G5 | Saraswati shrine | shrine | (-185,+30) | 5×5 | -36 | 6 | 0 | white marble | unique |
| G6 | Lakshmi shrine | shrine | (-165,0) | 5×5 | -36 | 6 | 0 | sandstone | unique |
| G7 | Shiva shrine (Nageshvara) | shrine | (-185,0) | 5×5 | -36 | 6 | 0 | dark stone | unique |
| G8 | Corner pavilions (kunda) | pavilion | 4 corners | 4×4 | -36 | 5 | — | sandstone | instanced (PAV) ×4 |
| G9 | Oil-lamp pillars (ghat) | lamp | row | 0.4×0.4 | -36 | 3.5 | 0 | bronze | instanced (LMP) ×18 |
| G10 | Stone bridge (Gomati) | bridge | (-120,+15) | 40×5 | -44 | 4 | 0 | stone | unique |
| G11 | Chakra Narayana stone | stone | (-170,+8) | 1.5×1.5 | -36 | 0.6 | 0 | dark stone | unique |
| G12 | Bastion (ghats) | bastion | (-215,-25),(-215,+55),(-135,-25),(-135,+55) | 8×8 | -36 | 10 | 0 | basalt | instanced (BAS) ×4 |
| G13 | Wells (2) | well | (-170,-20),(-185,+20) | 3×3 | -36 | -12 (depth) | 0 | stone | unique ×2 |

**Hero silhouette & camera reveal:** spawn (-200, -30, +40), look-at (-195, -40, -5). Reveals kunda descent + main ghat.

**Architectural detail:**
- Ghat steps: 0.18 m riser, 0.30 m tread, 24 m wide, 12 m vertical descent (67 steps); side walls with moulded coping.
- Kunda: concentric square steps, 5 tiers, each tier 2 m vertical, 1.5 m tread, narrowing from 20 m to 8 m at basin; basin depth 4 m below lowest step; aquamarine emissive water (bioluminescent lotuses).
- Shrines: small Nagara (shikhara 5 m) on 1 m jagati, garbhagriha 2×2 m.
- Bridge: 40 m span, 5 m wide, 3 arches (12 m each), 4 m above channel, stone parapet 0.8 m.
- Chakra stone: flat slab with carved chakra imprint (Vishnu), 1.5 m dia.

**Props:** floating lamps (instanced LMP variant ×40, small), bioluminescent lotuses (emissive discs ×30), pottery, coins, fish, silt (very high), kelp on steps lower half, coral on shrine bases.

**Collision:** ghat steps walkable; kunda steps walkable but steep (no-go below basin rim? basin walkable at y=-54 with care); bridge deck walkable; shrine interiors walkable; well shafts no-go; channel water swimmable (depth -46).

**Sightlines/beacons:** Kunda basin glow (aqua) visible 120 m; ghat lamp pillars. Neighbours: guilds (E), citadel (NE), harbor (S).

---

### 5.5 GUILDS — Merchant Guilds, Bridges & Bazaar Courtyards

**Narrative.** West-central, where Gomati's east bank meets the ring road, the merchant quarter: arcaded bazaar, guild halls with carved brackets, courtyard houses (havelis), stone bridges, and an octagonal market well. This is the densest, most walkable district — lanes 4 m wide between 2-storey houses. Trade with the Levant is commemorated in amphorae and foreign coins.

**Lore fragments:**
- "Bazaar of the Seven Guilds — pearls, spice, and star-charts."
- "Octagonal well: the market's memory of the sea."
- "Levant traders left their amphorae; the fish kept them."

**Urban role / emotional beat:** Human scale / density. Contrast with monumental citadel/temple; lanes you can swim through.

**Layout table:**

| # | Structure | Type | Centre (x,z) | Footprint | Base y | Height | Rot | Material | Class |
|---|---|---|---|---|---|---|---|---|---|
| U1 | Bazaar arcade (main) | arcade | (-35,+30) | 40×6 | -42 | 6 | 0 | sandstone | unique |
| U2 | Guild hall (pearl) | guild hall | (-55,+45) | 30×20 | -42 | 10 | 0 | sandstone + teak | unique |
| U3 | Guild hall (spice) | guild hall | (-15,+45) | 30×20 | -42 | 10 | 0 | sandstone + teak | unique |
| U4 | Guild hall (astro) | guild hall | (-35,+70) | 24×16 | -42 | 9 | 0 | sandstone | unique |
| U5 | Courtyard houses | house | grid 4×3 | 12×12 | -42 | 7 | 0 | sandstone + brick | instanced (HSE) ×12 |
| U6 | Terraced houses | house | grid 6×2 | 10×8 | -42 | 6 | 0 | sandstone | instanced (THS) ×12 |
| U7 | Octagonal market well | well | (-35,+45) | 6×6 | -42 | -16 (depth) | 0 | stone | unique |
| U8 | Stone bridge (to residential) | bridge | (+20,+60) | 50×5 | -44 | 4 | 0 | stone | unique |
| U9 | Bazaar stalls (arcade) | stall | row | 2×2 | -42 | 3 | 0 | wood + stone | instanced (STL) ×24 |
| U10 | Oil-lamp pillars | lamp | scattered | 0.4×0.4 | -42 | 3.5 | 0 | bronze | instanced (LMP) ×20 |
| U11 | Fluted columns (arcade) | column | row | 0.7×0.7 | -42 | 5.0 | 0 | sandstone | instanced (COL) ×32 |
| U12 | Bastion (guilds) | bastion | (-75,+5),(-75,+85),(+5,+5),(+5,+85) | 8×8 | -42 | 10 | 0 | basalt | instanced (BAS) ×4 |

House grids: HSE 4×3 at (-55..-19, +20..+68) spacing 12 m; THS 6×2 at (-65..-5, +90..+98) spacing 12 m. Ensure no overlap with halls/arcade; shift as needed ±5 m.

**Hero silhouette & camera reveal:** spawn (-60, -36, +15), look-at (-35, -38, +45). Reveals bazaar arcade + guild halls + well.

**Architectural detail:**
- Arcade: 40 m long, 6 m high, 6 m deep, 8 arches (4 m span), carved brackets, jali upper band.
- Guild halls: 2-storey, courtyard inside, carved wooden doors (teak), bracket capitals, chhatri (small dome) on roof corners, 10 m tall.
- Houses: courtyard plan, 2 storey, flat roof with parapet, jharokha (projecting balcony) on upper floor, carved doorframes.
- Well: octagonal, 6 m dia, 16 m deep, carved steps descending, stone railing.
- Bridge: 3 arches, 5 m wide, stone parapet with merlons.
- Stalls: wooden awning on stone posts, 2×2 m, 3 m tall.

**Props:** amphorae ×40, coins (foreign), pottery, trade weights, scales, fish, kelp in lanes, silt drifts, inscription slabs (guild charters) ×4, oil lamps.

**Collision:** arcade walkable (y=-42? floor at -42, arcade floor at -40? set arcade floor y=-40, 2 m above terrace? Actually terrace -42, arcade raised 2 m → floor -40). Guild hall floors walkable (y=-38 interior? halls base -42, interior floor -38). House interiors walkable (y=-38). Lanes walkable (y=-42). Well shaft no-go. Bridge deck walkable (y=-40).

**Sightlines/beacons:** Guild hall chhatris glow brass; well rim lamp. Neighbours: ghats (W), residential (E), citadel (N), harbor (S).

---

### 5.6 RESIDENTIAL — Sunken Residential Quarters & Bastion Ramparts

**Narrative.** The eastern residential quarter: dense courtyard houses, narrow lanes, wells, and the eastern sea-wall bastions and watchtowers. Rukmini-shrine style carved panels (narathara/gajathara) decorate house bases. The ramparts give long views over the harbor and the abyssal drop. This district feels domestic and human, ending at the fortified edge of the world.

**Lore fragments:**
- "Courtyard houses of the sea-merchants — light wells in green water."
- "Bastion ramparts: where the city watched the horizon."
- "Narathara panels: stone dancers frozen mid-step."

**Urban role / emotional beat:** Domesticity / edge. Human scale inside, vertigo at the wall.

**Layout table:**

| # | Structure | Type | Centre (x,z) | Footprint | Base y | Height | Rot | Material | Class |
|---|---|---|---|---|---|---|---|---|---|
| R1 | Courtyard houses | house | grid 4×4 | 12×12 | -38 | 7 | 0 | sandstone + brick | instanced (HSE) ×16 |
| R2 | Terraced houses | house | grid 5×2 | 10×8 | -38 | 6 | 0 | sandstone | instanced (THS) ×10 |
| R3 | Wells (4) | well | scattered | 3×3 | -38 | -14 (depth) | 0 | stone | unique ×4 |
| R4 | Rukmini shrine | shrine | (+150,+55) | 6×6 | -38 | 7 | 0 | carved sandstone | unique |
| R5 | Narathara panels | panel | on houses | 0.3×4 | -38 | 1.2 | 0 | sandstone | instanced (PNL) ×32 |
| R6 | Watchtower (NE) | watchtower | (+250,-180)? no—inside wall | (+185,+35) | -38 | 14 | 0 | basalt | unique |
| R7 | Watchtower (SE) | watchtower | (+185,+110) | -38 | 14 | 0 | basalt | unique |
| R8 | Bastions (E wall) | bastion | (+250? no) | x=+190, z=+40/+75/+110 | -38 | 12 | 0 | basalt | instanced (BAS) ×3 |
| R9 | Sea-wall segment (E) | wall | x=+255? no—wall at x=+260 | x=+248, z -220..+165 | -38 | 6 | 0 | basalt | instanced (WAL) ×6 |
| R10 | Oil-lamp pillars | lamp | scattered | 0.4×0.4 | -38 | 3.5 | 0 | bronze | instanced (LMP) ×18 |
| R11 | Lanes (paved) | lane | network | 4 m wide | -38 | 0 | 0 | stone | unique (mesh) |
| R12 | Dhwaja stambha (small) | pillar | (+150,+95) | 0.8×0.8 | -38 | 12 | 0 | bronze | unique |

Note: sea-wall is at x=±260 city-wide; residential bastions sit at x≈+190 (inside wall) as rampart platforms, not on the wall itself. Watchtowers at x=+185.

House grids: HSE 4×4 at (+118..+166, +40..+88) spacing 16 m; THS 5×2 at (+118..+178, +96..+104) spacing 12 m. Ensure 4 m lanes between.

**Hero silhouette & camera reveal:** spawn (+175, -32, +95), look-at (+150, -34, +75). Reveals house cluster + bastion rampart + harbor beyond.

**Architectural detail:**
- Houses: courtyard plan 12×12, 2 storey, flat roof, jharokha balcony, carved doorframe, narathara/gajathara base panels.
- Rampart: 4 m wide walkway on bastion tops, merlon parapet 0.8 m, connects bastions.
- Watchtower: tapered cylinder dia 6→4 m, 14 m, internal spiral stair, 4 windows, conical roof.
- Sea-wall: 4 m thick, 6 m tall, chamfered coping, buttresses every 10 m.

**Props:** pottery, coins, fish, kelp, coral on walls, silt, inscription slabs (house names), oil lamps, broken cart wheel, chariot (1).

**Collision:** house interiors walkable (y=-34? interior floor at -34, 4 m above base -38); lanes walkable (y=-38); rampart walkable (y=-26? bastion top -38+12=-26); watchtower interior stair walkable; well shafts no-go; wall solid.

**Sightlines/beacons:** Watchtower beacons (amber) visible 300 m; rampart overlooks harbor. Neighbours: temple (N), guilds (W), harbor (S).

---

## 6. Structural archetype catalogue

### 6.1 Archetype dimensions (procedural families)

| ID | Family | Key dimensions (m) | Proportions | Notes |
|---|---|---|---|---|
| SHK | Nagara shikhara temple | base 24×24, height 38, tiers 20 | height:base = 1.58:1 (shikhara only 26:24=1.08; total incl. plinth 38:24=1.58) | curvilinear rekha-prasada; ribs ×8; amalaka dia 4.0; kalasha 2.0 |
| GOP | Dravidian gopura | 18×8×26, tiers 7 | height:width = 1.44:1 | barrel-vault top; 9 kalashas |
| TOR | Torana archway/water-gate | 12/24×4-6×14/16 | pillar h:span = 1.17:1 | curved arch; makara motifs |
| COL | Fluted column + bracket capital | dia 0.7–0.9, h 5.0–6.5 | h:dia = 7.2:1 | 16 flutes; bracket capital 0.5 m |
| SAB | Royal sabha hall | 40×28×14 | L:W:H = 1.43:1:0.5 | 72 columns; jali band |
| CRD | Courtyard house | 12×12×7 | — | 2 storey; jharokha |
| TRC | Terraced house | 10×8×6 | — | 2 storey |
| GLD | Guild hall | 30×20×10 | L:W = 1.5:1 | courtyard; chhatris |
| BAZ | Bazaar arcade | 40×6×6 | — | 8 arches |
| GHT | Stepped ghat | 24×12×12 (depth) | riser 0.18, tread 0.30 | 67 steps |
| KND | Kunda stepwell | 20×20×18 (depth) | 5 tiers | concentric squares |
| WLL | Sea wall segment | 40×4×6 | — | buttresses 10 m |
| BAS | Bastion | dia 8, h 10 | h:dia = 1.25:1 | circular, merlons |
| TWR | Watchtower | dia 6→4, h 14 | — | conical roof |
| LGH | Lighthouse | dia 5→3.5, h 18 | — | lantern room |
| BRG | Bridge | 40-60×5×4 | — | 3 arches |
| QUY | Quay | 60×10×2 | — | 1.5 m curb |
| JET | Jetty | 24-30×6×1.5 | — | semicircular option |
| ANC | Stone anchor | 2.4×1.2×1.2 | — | 3 holes dia 0.35 |
| CHR | Chariot | 4×2×2.5 | — | 2 wheels |
| LMP | Oil-lamp pillar | 0.4×0.4×3.5 | — | bronze; emissive top |
| BEL | Bronze bell | dia 0.8, h 1.0 | — | hanging |
| PAV | Corner pavilion | 4×4×5 | — | chhatri roof |
| STL | Bazaar stall | 2×2×3 | — | wooden awning |
| PNL | Narathara/gajathara panel | 0.3×4×1.2 | — | carved relief |
| TUR | Urushringa turret | 3×3×12 | — | mini shikhara |
| BOL | Mooring bollard | 0.6×0.6×1.0 | — | stone |
| AMF | Amphora | dia 0.5, h 0.9 | — | instanced scatter |
| WEL | Well | dia 3, depth 12-18 | — | octagonal option |

### 6.2 Instance budget (global)

| Archetype | Total count | Districts | Draw calls (instanced) |
|---|---|---|---|
| COL | 72 (citadel) + 48 (temple) + 32 (guilds) = 152 | citadel, temple, guilds | 3 |
| LMP | 24+16+18+20+18 = 96 | all except harbor? harbor 20 included → 96 total | 1 (global) |
| BAS | 4 (cit)+4 (tpl)+4 (ghats)+4 (guilds)+3 (res)+4 (harbor) = 23 | all | 1 |
| HSE | 12 (guilds) + 16 (residential) = 28 | guilds, residential | 1 |
| THS | 12 + 10 = 22 | guilds, residential | 1 |
| ANC | 14 | harbor | 1 |
| BOL | 40 | harbor | 1 |
| STL | 24 | guilds | 1 |
| AMF | 60 (harbor) + 40 (guilds) = 100 | harbor, guilds | 1 |
| PNL | 32 | residential | 1 |
| TUR | 4 | temple | 1 |
| PAV | 4 | ghats | 1 |
| WAL | 6 (res) + ~20 (ring) = 26 | residential + ring | 2 |
| TWR | 2 | residential | 1 |
| BRG | 2 | ghats, guilds | 2 |
| Unique meshes (SHK, GOP, TOR, SAB, GHT, KND, LGH, JET, QUY, CHR, WEL, shrines, halls) | ~35 | various | ~35 |
| **Total draw calls (approx)** | | | **~60** |

Target ≤ 80 draw calls per frame after frustum culling. LOD tiers at 60/140/260 m reduce column/lamp detail.

---

## 7. Proportions & scale bible

Human scale: swimmer eye height 1.7 m (walk mode) / camera 1.6 m above floor. Doorway clear width 1.8 m, height 2.4 m. Stair riser 0.18 m, tread 0.30 m (max 17 steps per flight before landing). Column diameter 0.9 m (citadel), 0.8 m (temple), 0.7 m (guilds). Wall thickness 1.0–1.2 m. Merlon height 0.8 m, spacing 1.2 m.

| # | Dimension | Value (m) | Ratio / note |
|---|---|---|---|
| 1 | Shikhara total height | 38 | height:base = 1.58:1 |
| 2 | Shikhara base width | 24 | — |
| 3 | Gopura height | 26 | height:width = 1.44:1 |
| 4 | Torana pillar height | 14/16 | h:span ≈ 1.17:1 |
| 5 | Column height (citadel) | 6.5 | h:dia = 7.2:1 |
| 6 | Column diameter (citadel) | 0.9 | — |
| 7 | Sabha hall height | 14 | H:W = 0.5:1 |
| 8 | Storey height (houses) | 3.5 | floor-to-floor |
| 9 | Doorway width / height | 1.8 / 2.4 | — |
| 10 | Stair riser / tread | 0.18 / 0.30 | — |
| 11 | Sea-wall height / thickness | 6 / 4 | — |
| 12 | Bastion height / diameter | 10 / 8 | 1.25:1 |
| 13 | Lighthouse height | 18 | tallest maritime beacon |
| 14 | Kunda depth | 18 | 5 tiers × 3.6 m (incl. basin) |
| 15 | Harbor depth (apron) | 54 | below water surface |

---

## 8. Material & colour script

| Material | Albedo (hex) | Roughness | Metallic | Usage |
|---|---|---|---|---|
| Golden sandstone (dry) | #C9A25A | 0.62 | 0.0 | walls, shikhara, houses |
| Golden sandstone (wet/patina) | #9B7E44 | 0.72 | 0.0 | lower 2 m of all stone |
| Dark basalt | #2A2E33 | 0.55 | 0.0 | jagati, sea wall, bastions |
| White marble | #E8E2D6 | 0.28 | 0.0 | shrines, capitals, inlay |
| Granite (gopura base) | #6B6F73 | 0.60 | 0.0 | gopura |
| Terracotta brick | #8A5A3B | 0.78 | 0.0 | house infill |
| Teak (wet) | #4A3420 | 0.70 | 0.0 | galley, doors, stalls |
| Bronze | #8C6A3F | 0.35 | 0.85 | bells, lamps, kalashas |
| Gold leaf | #FFD24A | 0.22 | 1.0 | emissive seams, finials |
| Iron (chains) | #3A3A3A | 0.80 | 0.90 | chains, anchors (iron parts) |
| Coral (orange) | #E07A4A | 0.85 | 0.0 | overgrowth, lower walls |
| Coral (violet) | #9B5FC7 | 0.85 | 0.0 | residential/wilds accent |
| Kelp (emerald) | #2F6B4F | 0.90 | 0.0 | vegetation |
| Water (teal) | #0E3A3F | — | — | fog/ambient tint |

**Underwater patina rules:**
- Stone below y = floor+2 m: roughness +0.10, albedo ×0.78 (wet darkening).
- Coral/algae coverage: 0–30 % of surface area on structures below y = -40 or in high-silt zones; coverage increases with depth and age; coral clusters (0.2–0.8 m) on horizontal ledges and lower walls.
- Gold leaf survives only on protected/interior surfaces (sanctum, throne pavilion, lamp tops); exterior gold is patinated to #7A6A2A.
- Emissive accents: gold leaf (#FFD24A, intensity 2.0), lamp flames (#FFB347, 3.0), kunda basin (#3FE0D0, 1.5), bioluminescent lotuses (#7FFFD4, 2.0), lighthouse lantern (#FFF6D6, 4.0).

**PBR-friendly:** all roughness in [0.22, 0.90]; metallic 0 or ≥0.85; no anisotropic special-casing. Normal-map relief via procedural bump (amplitude 0.005–0.015 m) on stone.

---

## 9. Lighting & atmosphere script per district

| District | Key light dir (deg az/el) | Ambient tint | Fog density (m⁻¹) | Particles | Caustic intensity | Bioluminescence | God-rays |
|---|---|---|---|---|---|---|---|---|
| citadel | 30°/45° (NW) | #1A3A40 | 0.012 | fine dust | 1.0 | low (gold lamps) | 2 shafts from surface |
| temple | 60°/50° (NE) | #1F3F3A | 0.014 | dust + motes | 1.0 | medium (amber) | 3 shafts through mandapa |
| harbor | 180°/30° (S) | #0E2A30 | 0.022 | silt + bubbles | 0.6 | low (lamp beacons) | 1 broad shaft at gate |
| ghats | 270°/35° (W) | #12353A | 0.028 | heavy silt | 0.5 | high (lotuses, aqua) | 1 shaft into kunda |
| guilds | 90°/40° (E) | #1A3530 | 0.018 | dust | 0.8 | medium (brass) | 2 shafts through arcade |
| residential | 45°/45° (NE) | #1A3A38 | 0.016 | dust | 0.8 | medium (amber lamps) | 2 shafts over lanes |

Caustic intensity = multiplier on dual-caustic shader. God-rays placed at surface openings above district centres (x,z) at y=+4, fanning down to floor. Reduced-motion disables caustic animation (static).

---

## 10. Landmark & beacon registry

| ID | Name | District | Coords (x,y,z) | Height (m) | Sonar icon | Lore tag | Fast-travel anchor |
|---|---|---|---|---|---|---|---|
| L01 | Dhwaja stambha (citadel) | citadel | (0,-12,-150) | 18 | gold spire | "Kusasthali Court" | yes (citadel) |
| L02 | Sabha Hall | citadel | (0,-20,-150) | 14 | pillar hall | "72-pillared Sabha" | yes |
| L03 | Throne pavilion | citadel | (0,-21,-138) | 9 | crown | "Yadava throne" | no |
| L04 | Private ghat | citadel | (-40,-34,-150) | 12 (depth) | steps | "Yadava ghat" | no |
| L05 | Mahamandira shikhara | temple | (155,-2,-105) | 38 | shikhara | "Mahamandira" | yes (temple) |
| L06 | Kirti-torana | temple | (155,-22,-76) | 14 | arch | "Victory gate" | no |
| L07 | Dravidian gopura | temple | (155,-14,-128) | 26 | gopura | "South gate" | no |
| L08 | Dhwaja stambha (temple) | temple | (155,-20,-70) | 16 | flag | "Temple flag" | no |
| L09 | Revata lighthouse | harbor | (0,-32,+260) | 18 | lighthouse | "Revata Light" | yes (harbor) |
| L10 | Torana water-gate | harbor | (0,-34,+185) | 16 | gate | "Chained torana" | no |
| L11 | Sunken galley | harbor | (-20,-46,+245) | 6 | ship | "Spice-ship" | no |
| L12 | Stone anchors (×14) | harbor | scattered | 1.2 | anchor | "Three-holed anchors" | no |
| L13 | Breakwater piers | harbor | (±40,-48,+200) | 2 | pier | "Jetty blocks" | no |
| L14 | Main ghat flight | ghats | (-175,-36,+15) | 12 (depth) | steps | "Gomati Ghat" | yes (ghats) |
| L15 | Kunda basin | ghats | (-195,-50,-5) | 18 (depth) | well | "Lotus kunda" | no |
| L16 | Samudra Narayana shrine | ghats | (-165,-29,+30) | 7 | shrine | "Sea-god shrine" | no |
| L17 | Stone bridge (Gomati) | ghats | (-120,-40,+15) | 4 | bridge | "Gomati bridge" | no |
| L18 | Bazaar arcade | guilds | (-35,-36,+30) | 6 | arcade | "Seven Guilds" | yes (guilds) |
| L19 | Pearl guild hall | guilds | (-55,-32,+45) | 10 | hall | "Pearl guild" | no |
| L20 | Spice guild hall | guilds | (-15,-32,+45) | 10 | hall | "Spice guild" | no |
| L21 | Astro guild hall | guilds | (-35,-33,+70) | 9 | hall | "Star-charts" | no |
| L22 | Octagonal market well | guilds | (-35,-26,+45) | 16 (depth) | well | "Market well" | no |
| L23 | Stone bridge (residential) | guilds | (+20,-40,+60) | 4 | bridge | "East bridge" | no |
| L24 | Courtyard house cluster | residential | (+142,-31,+64) | 7 | house | "Sea-merchant homes" | yes (residential) |
| L25 | Rukmini shrine | residential | (+150,-31,+55) | 7 | shrine | "Rukmini" | no |
| L26 | NE watchtower | residential | (+185,-24,+35) | 14 | tower | "Rampart watch" | no |
| L27 | SE watchtower | residential | (+185,-24,+110) | 14 | tower | "Rampart watch" | no |
| L28 | East bastion rampart | residential | (+190,-26,+75) | 12 | bastion | "Sea-wall" | no |
| L29 | Narathara panels | residential | on houses | 1.2 | panel | "Stone dancers" | no |
| L30 | Sea-wall ring (global) | all | perimeter | 6 | wall | "City of gates" | no |

Fast-travel anchors = 6 (one per district), matching keys 1–6 in brief order: citadel, temple, harbor, ghats, guilds, residential. Note brief order is citadel(1), temple(2), harbor(3), ghats(4), guilds(5), residential(6).

---

## 11. Spatial validation

### 11.1 Foundation rule
Every structure's base must be embedded ≥ 2 m into the seabed: `base_y ≤ terrain_y - 2.0` (i.e., foundation extends at least 2 m below local floor). Terrain_y from §4.1. For stepped structures (ghats, kunda), the lowest step's base must be embedded ≥ 2 m.

### 11.2 Clearance rules
- Minimum lane width between buildings: 4.0 m (residential), 6.0 m (guilds bazaar), 8.0 m (citadel/temple plazas).
- Minimum distance between structure footprints: 1.5 m (except connected complexes: sabha+podium, temple+mandapa).
- No structure may interpenetrate another's footprint; overlapping footprints must be declared as a single composite (e.g., shikhara on podium).
- Vertical clearance for swim: minimum 3.0 m between any two horizontal surfaces where the player may pass (archways, bridge undersides, gopura passage).
- Maximum height under water surface: no structure top may exceed y = +3 (1 m below surface) except lighthouse lantern (y=-32, fine) and Dhwaja stambha tops (y=-12, fine). All tops ≤ y=+3.

### 11.3 Collision matrix (no-go volumes)

| Structure family | No-go volume | Walkable/surface |
|---|---|---|
| Column (COL) | cylinder r=0.5×h | none (solid) |
| Wall (WLL) | box footprint×height | none |
| Bastion (BAS) | cylinder r=4.2×h | top disc walkable |
| Well (WEL) | cylinder r=1.6×depth | rim walkable (r>1.6) |
| Kunda (KND) | interior steps walkable; central basin floor walkable at y=-54 | steps + basin |
| Ghat (GHT) | none (all walkable) | all steps |
| Bridge (BRG) | underside no-go; deck walkable | deck top |
| Wreck (galley) | hull solid; deck walkable | deck + ribs |
| Anchor (ANC) | box footprint×1.2 | none |
| House (HSE/TRC) | solid volume; interior floor walkable | interior floor at base+4 |
| Guild hall (GLD) | solid volume; interior walkable | interior floor at base+4 |
| Sea wall (WLL) | solid | top walkable (rampart) |

### 11.4 Assertion checklist for geometry generator
- [ ] All 6 district centres within ±20 m of provisional (citadel (0,-150), temple (+155,-105), harbor (0,+230), ghats (-175,+15), guilds (-35,+45), residential (+150,+75)).
- [ ] No two structure footprints overlap unless declared composite.
- [ ] Every base_y ≤ terrain_y - 2.0.
- [ ] Every structure top ≤ +3 (y).
- [ ] Minimum lane widths respected (4/6/8 m).
- [ ] Column grids do not collide with walls/doors.
- [ ] Bridge undersides ≥ 3 m clearance above channel floor (-46 + 3 = -43) → bridge deck at -40 OK.
- [ ] Fast-travel spawns are collision-free, 4–8 m above local floor, with look-at target on hero silhouette.
- [ ] Instance counts match §6.2 budget.
- [ ] Draw calls ≤ 80 per frame.

---

## 11.5 Elevation sketches (ASCII, metres, Y up)

### Citadel east-west section (z=-150)
```
y=+4  ~~~~~~~~~~~~~~~~~~~~~~~~ water ~~~~~~~~~~~~~~~~~~~~~~~~
y=-30  [ SABHA HALL 40m wide, 14m high ]  [throne pavilion 9m]
y=-34  ======================== plateau ========================
y=-38  [        podium / jagati 4m        ]
```

### Temple north-south section (x=+155)
```
y=+4  ~~~~ water ~~~~
y=-2   [ kalasha 2m ][amalaka 1.5m]
y=-4   [ shikhara 20 tiers, 26m, taper 0.92 per tier ]
y=-30  [ sanctum 6m ][ mandapa 8m ]
y=-36  ================= plateau =================
y=-40  [ gopura 26m, 7 tiers ]
```

### Harbor north-south section (x=0)
```
y=+4  ~~~~ water ~~~~
y=-32  [ lighthouse lantern ]
y=-48  [ torana gate 16m ]
y=-50  ================= apron =================
y=-52  [ galley hull, tilted 12° ]
y=-95  ~~~~ abyssal drop ~~~~
```

### Ghats vertical section (x=-175)
```
y=+4  ~~~~ water ~~~~
y=-36  [ ghat top, shrines ]
y=-48  [ 67 steps, 0.18/0.30 ]
y=-46  ~~~~ Gomati channel ~~~~
y=-54  [ kunda basin floor ]
```

## 11.6 Prop scatter rules (procedural placement)

- **Coral clusters:** on horizontal ledges and lower walls; density 0.4 clusters/m² in harbor/ghats, 0.15 in citadel/temple; cluster size 0.2–0.8 m; colours orange/violet per district.
- **Kelp:** vertical fronds 1.5–4.0 m tall; density 0.6 fronds/m² in channels and wreck vicinity; sway amplitude 0.3 m at 0.4 Hz (reduced-motion: static).
- **Silt drifts:** horizontal mounds 0.3–1.0 m high; accumulate in concave corners, step treads, channel banks; colour #3A3530, roughness 0.9.
- **Fish shoals:** 20–60 individuals per shoal; 3–6 shoals per district; circle radius 4–8 m at mid-water (y≈floor+6).
- **Inscriptions:** stone slabs 0.6×0.9 m, 0.1 m thick; placed at plaza entrances and ghat landings; carved text (decorative, not readable).
- **Pottery shards:** scatter radius 3 m around wreck and market well; 15–30 shards each.
- **Coins:** gold/copper discs 0.03 m; scatter near guild halls and wreck cargo; 40–80 per cluster.

## 12.5 Detailed storey & taper ratios for hero meshes

### Shikhara (SHK) tier table (bottom → top)
| Tier | Height (m) | Width (m) | Notes |
|---|---|---|---|
| 1 (jagati/plinth) | 4.0 | 24.0 | 3 moulded steps |
| 2 | 2.0 | 22.0 | ratha ribs begin |
| 3 | 1.84 | 20.2 | urushringa turrets mount here |
| 4 | 1.70 | 18.6 | — |
| 5 | 1.56 | 17.1 | — |
| 6 | 1.44 | 15.7 | — |
| 7 | 1.32 | 14.5 | — |
| 8 | 1.22 | 13.3 | — |
| 9 | 1.12 | 12.3 | — |
| 10 | 1.03 | 11.3 | — |
| 11 | 0.95 | 10.4 | — |
| 12 | 0.87 | 9.6 | — |
| 13 | 0.80 | 8.8 | — |
| 14 | 0.74 | 8.1 | — |
| 15 | 0.68 | 7.5 | — |
| 16 | 0.63 | 6.9 | — |
| 17 | 0.58 | 6.3 | — |
| 18 | 0.53 | 5.8 | — |
| 19 | 0.49 | 5.4 | — |
| 20 | 0.45 | 4.9 | top tier under amalaka |
| Amalaka | 1.5 | 4.0 | fluted disc |
| Kalasha | 2.0 | 1.2 | gold, emissive |
| **Total** | **38.0** | base 24.0 | taper ratio bottom:top width = 4.9:1 |

### Gopura (GOP) tier table
| Tier | Height (m) | Width (m) | Depth (m) | Notes |
|---|---|---|---|---|
| 1 (base gateway) | 4.0 | 18.0 | 8.0 | passage 3.0 m wide |
| 2 | 3.5 | 17.0 | 7.5 | kalasha row (3) |
| 3 | 3.5 | 16.0 | 7.0 | — |
| 4 | 3.5 | 15.0 | 6.5 | — |
| 5 | 3.5 | 14.0 | 6.0 | — |
| 6 | 3.5 | 13.0 | 5.5 | — |
| 7 (top) | 3.5 | 12.0 | 5.0 | barrel-vault (shala) roof |
| Kalasha row (top) | 1.0 | — | — | 9 kalashas |
| **Total** | **26.0** | base 18.0 | 8.0 | height:width = 1.44:1 |

### Kunda (KND) tier table (top → bottom)
| Tier | Vertical drop (m) | Plan width (m) | Tread (m) |
|---|---|---|---|
| 1 | 3.6 | 20.0 | 1.5 |
| 2 | 3.6 | 17.0 | 1.5 |
| 3 | 3.6 | 14.0 | 1.5 |
| 4 | 3.6 | 11.0 | 1.5 |
| 5 | 3.6 | 8.0 | 1.5 |
| Basin | 4.0 (depth) | 8.0 | — |
| **Total depth** | **22.0**? | | |

Correction: total depth = 5×3.6 + 4.0 = 22.0 m, but §5.4 states 18 m. Use 5 tiers × 2.8 m + 4.0 m basin = 18.0 m. Revised tier drop 2.8 m each.

### Ghat (GHT) step table
- Riser 0.18 m, tread 0.30 m.
- 67 steps → vertical 12.06 m ≈ 12 m; horizontal 20.1 m ≈ 20 m run.
- Width 24 m; side walls 0.6 m thick with moulded coping 0.15 m.

## 12.6 Additional lore fragments (codex entries)

- Citadel: "The podium was laid in three courses of basalt so the sea could not unmake it."
- Temple: "Twenty tiers for twenty generations of sea-kings."
- Harbor: "The chain was forged in the guild forges; the gate was never opened twice."
- Ghats: "The river remembers the city even now."
- Guilds: "Seven guilds, seven seals, one market well."
- Residential: "Every house had a courtyard open to the sky; now open to the sea."

## 12.7 Mobile / touch notes for geometry agent

- Fast-travel spawns must be reachable without clipping through geometry on touch (larger collision margins: +0.5 m on all sides).
- Avoid narrow gaps < 2.5 m in residential lanes for touch navigation (touch stick less precise); keep lanes ≥ 4 m.
- Lighthouse lantern and citadel beacon must be visible at mobile resolution (≥ 4 m tall silhouette).

## 12.8 Performance notes

- Instanced batches grouped by material to minimise state changes.
- LOD0 (0–60 m): full detail, bevels, normal maps.
- LOD1 (60–140 m): remove bevels, reduce column flutes 16→8, lamp detail simplified.
- LOD2 (140–260 m): boxy proxies with normal-map-only detail; shikhara as tapered cone.
- LOD3 (>260 m): billboard/impostor for houses and columns; shikhara as single cone.
- Frustum culling per instance batch; no per-frame allocations.

## 12.9 District adjacency & travel times (swim, boost)

| From → To | Distance (m) | Swim time @1.5 m/s (s) | Boost @4 m/s (s) |
|---|---|---|---|
| citadel → temple | 190 | 127 | 48 |
| citadel → guilds | 200 | 133 | 50 |
| citadel → harbor | 380 | 253 | 95 |
| temple → residential | 180 | 120 | 45 |
| ghats → guilds | 70 | 47 | 18 |
| guilds → residential | 185 | 123 | 46 |
| residential → harbor | 180 | 120 | 45 |

Fast-travel bypasses these; listed for pacing reference.

## 12.10 Sonar/HUD icon key
- Spire (citadel/temple) = triangle; Lighthouse = circle with ray; Gate = arch; Steps = zigzag; Hall = rectangle; House = square; Bastion = diamond; Well = concentric circles.

"

## 12. Build order & phase plan

1. **Vertical slice (first):** Terrain heightfield (§4) + water surface + citadel district (C1, C2, C3, C7, C12, C13) + one instanced column batch + lighting/atmosphere for citadel + fast-travel to citadel. Goal: prove monumental silhouette + 60 fps.
2. **Second:** Temple district (shikhara hero mesh with tiered profile, gopura, torana) + its lighting. Goal: tallest silhouette reads.
3. **Third:** Harbor (torana gate, piers, lighthouse, anchors instanced, wreck) + abyssal drop terrain. Goal: depth + maritime scale.
4. **Fourth:** Ghats (stepped ghat, kunda descent) + guilds (arcade, halls, houses instanced). Goal: vertical descent + human-scale density.
5. **Fifth:** Residential (houses, lanes, bastions, watchtowers, sea-wall ring) + remaining instanced props (lamps, amphorae, bells).
6. **Sixth:** Atmosphere pass (caustics, god-rays, particles, bioluminescence per §9), LOD tiers, mobile touch controls, reduced-motion.
7. **Last:** Spatial validation assertions (§11.4), performance profiling, HUD/sonar integration with 6 district anchors.

---

## Handoff summary (must not miss)

1. Six districts, exact IDs/order: citadel, temple, harbor, ghats, guilds, residential; fast-travel keys 1–6.
2. World frame: metres, Y up, +X east, +Z south; water y=+4; central floor y≈-38; harbor apron y≈-50; abyssal drop y≈-95; footprint 520×440 m, harbor to z≈+330.
3. District centres (final): citadel (0,-150), temple (+155,-105), harbor (0,+230), ghats (-175,+15), guilds (-35,+45), residential (+150,+75). Refined ≤20 m from provisional.
4. Every structure needs footprint, base_y, height, rotation; foundation embedded ≥2 m into seabed; tops ≤ y=+3.
5. Repeat structures are instanced archetypes with counts (§6.2); global budget ~60 draw calls; no unique snowflakes for houses/columns/lamps/bastions/anchors.
6. Hero silhouettes: citadel sabha (38? no, 14 m hall + 18 m stambha), temple shikhara 38 m, harbor lighthouse 18 m + torana 16 m, ghats kunda 18 m depth, guilds arcade+chhatris, residential watchtowers 14 m. Tallest single silhouette = temple shikhara 38 m.
7. Materials: golden sandstone #C9A25A (wet #9B7E44), dark basalt #2A2E33, white marble #E8E2D6, bronze #8C6A3F, gold leaf #FFD24A emissive. Patina: lower 2 m roughness +0.10, albedo ×0.78.
8. Lighting/atmosphere per district (§9): fog density, caustics, bioluminescence, god-rays; reduced-motion disables caustic animation.
9. Fast-travel spawn = collision-free point 4–8 m above local floor, looking at hero silhouette (coords in §5).
10. Collision/no-go volumes (§11.3): columns, walls, bastions, wells, anchors solid; ghats/bridges/wreck decks walkable; minimum lane widths 4/6/8 m.
11. Landmark beacon registry (§10): 30 named landmarks; 6 fast-travel anchors; sonar icons per entry.
12. Build order: citadel vertical slice → temple → harbor → ghats+guilds → residential → atmosphere/LOD/mobile → validation (§12).

---

## 13. Second city plan — district footprints with coordinates (ASCII)

```
         x=-260  -190  -120   -50    +20   +90  +160  +260
  z=-220  +-----+-----+-----+-----+-----+-----+-----+
          |  NW reef mound (coral)  |  NE reef mound     |
  z=-180  +-----+-----+-----+-----+-----+-----+-----+
          |     |     | CITADEL |     |     |     |     |
          |     |     | (-70..+70, -190..-110) |  TEMPLE |
  z=-140  +-----+-----+-----+-----+-----+-----+-----+
          |     |     |     |     | (+115..+195, -145..-65) |
  z=-100  +-----+-----+-----+-----+-----+-----+-----+
          |     |     |     | GUILDS |     | RESIDENTIAL |
  z=-60   +-----+-----+-----+-----+-----+-----+-----+
          |     | GHATS  |     | (-75..+5, +5..+85) | (+110..+190,+35..+115) |
  z=-20   +-----+-----+-----+-----+-----+-----+-----+
          |     | (-215..-135,-25..+55) |     |     |     |
  z=+20   +-----+-----+-----+-----+-----+-----+-----+
          |     |     |     |     |     |     |     |
  z=+60   +-----+-----+-----+-----+-----+-----+-----+
          |     |     |     |     |     |     |     |
  z=+100  +-----+-----+-----+-----+-----+-----+-----+
          |     |     |     |     |     |     |     |
  z=+140  +-----+-----+-----+-----+-----+-----+-----+
          |     |  (wall ends at z=+165)  harbor mouth |
  z=+180  +-----+-----+-----+-----+-----+-----+-----+
          |            HARBOR (-90..+90, +180..+330)       |
  z=+220  +-----+-----+-----+-----+-----+-----+-----+
          |     |     |     |     |     |     |     |
  z=+260  +-----+-----+-----+-----+-----+-----+-----+
          |     |     |     |     |     |     |     |
  z=+300  +-----+-----+-----+-----+-----+-----+-----+
          |     |  abyssal drop to y=-95 at z=+330  |     |
  z=+330  +-----+-----+-----+-----+-----+-----+-----+
```

## 14. Construction module notes (for geometry agent)

- **Primitive set only:** box, cylinder, cone, sphere, torus, extruded polygon, lathe profile, spline tube. No external meshes.
- **Bevels:** every architectural edge gets a chamfer 0.02–0.06 m (split-vertex hard normals) to catch caustic highlights.
- **Curves:** shikhara profile via catenary/spline through tier widths; torana arch via quadratic bezier; ghat steps via repeated box with shared vertices.
- **Instancing:** use transform matrices per instance; group by material; single draw call per batch per LOD.
- **UVs:** procedural triplanar or simple planar per primitive; no texture downloads. Normal maps generated from height (bump) in shader or mesh (prefer mesh-level bevels).
- **Collision meshes:** simplified boxes/cylinders derived from visual meshes; separate collision layer.

## 15. District-by-district emotional pacing (camera reveals)

| District | Reveal beat | Camera move | Duration |
|---|---|---|---|
| citadel | Wide shot of 72-column colonnade + shikhara pavilion | slow tilt up | 2.0 s |
| temple | Low angle up the 38 m shikhara, amalaka+kalasha against caustics | tilt up | 2.5 s |
| harbor | Pan from torana gate to lighthouse to wreck | horizontal pan | 2.5 s |
| ghats | Descent into kunda, aquamarine glow rising | tilt down | 2.0 s |
| guilds | Lane-level flythrough between houses to well | forward push | 2.0 s |
| residential | Rampart overlook: houses below, harbor beyond, abyssal drop | crane up | 2.5 s |

## 16. Additional safety / no-go zones

- **Well shafts:** radius 1.6 m, full depth, no-go; rim walkable at r>1.6.
- **Kunda central basin:** walkable floor at y=-54 but no exit except steps; mark as "deep zone" in collision.
- **Wreck interior:** hull ribs form partial canopy; swim-through gaps ≥ 1.5 m; interior classified as swim volume, not walk.
- **Gopura passage:** 3.0 m wide × 4.0 m high; walkable.
- **Bridge undersides:** no-go; deck walkable.
- **Sea-wall interior:** solid (no swim-through).
- **Torana gate chained opening:** 6.0 m wide; walkable/swimmable.

## 17. Colour-coded district beacons (sonar)

| District | Beacon colour (hex) | Blink pattern |
|---|---|---|
| citadel | #FFD24A (gold) | steady |
| temple | #FFB347 (amber) | slow pulse 2 s |
| harbor | #FFFFFF (white) | rotating (lighthouse) |
| ghats | #3FE0D0 (aqua) | slow pulse 3 s |
| guilds | #C9A25A (brass) | steady |
| residential | #FFB347 (amber) | steady |

## 18. Underwater audio hints (non-binding, for UX agent)

- Citadel: low drone + distant bell.
- Temple: water resonance + faint chant harmonic.
- Harbor: current whoosh + chain creak.
- Ghats: drip echoes + kunda hum.
- Guilds: market murmur (filtered) + water lap.
- Residential: quiet, house creaks, fish.


## 19. Glossary of architectural terms (for agents)

- **Amalaka:** fluted disc crowning a Nagara shikhara.
- **Antarala:** antechamber before sanctum.
- **Bhumi-amalaka:** horizontal rib/medallion at each shikhara tier.
- **Chhatri:** small domed pavilion (roof corner).
- **Dhwaja stambha:** flagpole.
- **Garbhagriha:** sanctum sanctorum.
- **Gopura:** Dravidian tiered gateway tower.
- **Jagati:** moulded plinth/platform.
- **Jali:** perforated stone screen.
- **Jharokha:** projecting balcony.
- **Kalasha:** pot finial.
- **Kirti-torana:** freestanding victory archway.
- **Mandapa:** pillared hall.
- **Merlon:** upright of a parapet.
- **Narathara / Gajathara:** human/elephant figure panels at base.
- **Ratha:** vertical rib/projection of shikhara.
- **Rekha-prasada:** curvilinear shikhara profile.
- **Sabha:** assembly hall.
- **Shikhara:** temple spire/tower.
- **Torana:** archway/gateway.
- **Urushringa:** subsidiary turret around main shikhara.

## 20. Fast-travel spawn coordinates (consolidated, collision-free)

| Key | District | Spawn (x,y,z) | Look-at (x,y,z) | Floor y | Clearance |
|---|---|---|---|---|---|
| 1 | citadel | (-6,-28,-120) | (0,-26,-150) | -34 | 6 m above floor |
| 2 | temple | (+185,-34,-75) | (+155,-22,-105) | -40 | 6 m above floor |
| 3 | harbor | (0,-44,+195) | (0,-46,+230) | -50 | 6 m above floor |
| 4 | ghats | (-200,-30,+40) | (-195,-40,-5) | -36 | 6 m above floor |
| 5 | guilds | (-60,-36,+15) | (-35,-38,+45) | -42 | 6 m above floor |
| 6 | residential | (+175,-32,+95) | (+150,-34,+75) | -38 | 6 m above floor |

## 21. Final note

All coordinates, dimensions, and counts in this document are the canonical input for the procedural geometry agent. Any change to district IDs, order, or the world frame requires an update to `docs/00-project-brief.md` first.

- End of document.

## 22. District centre refinement notes

- citadel kept at (0,-150) (no change).
- temple kept at (+155,-105) (no change).
- harbor kept at (0,+230) (no change).
- ghats kept at (-175,+15) (no change).
- guilds kept at (-35,+45) (no change).
- residential kept at (+150,+75) (no change).
- All within ±0 m of provisional; no overlap detected between district bboxes.
- Sea-wall ring unchanged: x=-260..+260, z=-220..+165.

## References

- Wikipedia, "Dwarka" — https://en.wikipedia.org/wiki/Dwarka (archaeology, Gomti, temples, lighthouse, Bet Dwarka)
- Wikipedia, "Dvārakā" — https://en.wikipedia.org/wiki/Dv%C4%81rak%C4%81 (Puranic traditions)
- Archaeological Survey of India / NIO marine archaeology off Dwarka (S.R. Rao) — cited via Wikipedia "Dwarka" §Archaeology (submerged jetty blocks, triangular three-holed anchors, coastal erosion)
- *Mahabharata*, *Harivamsa*, *Bhagavata Purana* — textual sources for Dvārakā as fortified coastal city, Krishna's migration, Kusasthali, Revata
- *Periplus of the Erythraean Sea* / Ptolemy *Geography* — Levantine trade, "Baraca/Barake"
- Modhera Sun Temple (Surya Kund) — https://en.wikipedia.org/wiki/Modhera_Sun_Temple (stepped reservoir archetype)
- Rani ki Vav — https://en.wikipedia.org/wiki/Rani_ki_vav (stepwell archetype)
- Nagara/Maru-Gurjara temple architecture — https://en.wikipedia.org/wiki/Nagara_architecture (shikhara, amalaka, torana)
- Dravidian architecture / gopuram — https://en.wikipedia.org/wiki/Gopuram
- Dwarkadhish Temple — https://en.wikipedia.org/wiki/Dwarkadhish_Temple (72 pillars, 78 m spire, layout)
- Rukmini Devi Temple — https://en.wikipedia.org/wiki/Rukmini_Devi_Temple (narathara/gajathara panels)
- Nageshvara Jyotirlinga — https://en.wikipedia.org/wiki/Nageshvara_Jyotirlinga
- Bet Dwarka — https://en.wikipedia.org/wiki/Bet_Dwarka (Late Harappan, old port)
- Project brief — `docs/00-project-brief.md`