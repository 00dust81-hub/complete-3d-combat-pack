# Sources and Licenses — `03_Ordnance_And_C4`

All downloaded assets in this folder use verified open licenses (**CC0 1.0**, **CC BY 4.0**, **CC BY 3.0**, or **BSD-3-Clause**). Every model was header-validated (GLB magic/version/length/JSON chunk; glTF JSON + all referenced `.bin` and texture URIs present) and visually inspected via rendered Three.js studio previews in `previews/`.

**Total folder size:** ~31 MB (9 unique 3D models, 0 validation errors).

---

## Downloaded Models

### 1. `artillery_and_mortars/` — Real-World Photogrammetry Munition Scans (17.04 MB)

Source dataset: **DFKI UXO Dataset 2024** (*An Acoustic and Optical Dataset for the Perception of Underwater Unexploded Ordnance*)
- **Repository:** https://github.com/dfki-ric/uxo-dataset2024
- **Dataset / Archive:** https://zenodo.org/records/13778485 (`data_export_3dmodels.7z`)
- **Authors:** Nikolas Dahn, Miguel Bande Firvida, Proneet Sharma, Leif Christensen, Oliver Geisle, Jochen Mohrmann, Torsten Frey, Prithvi Kumar Sanghamreddy, Frank Kirchner (DFKI-RIC, OCEANS 2024)
- **License:** **BSD-3-Clause** (per Zenodo record metadata)
- **Processing applied:** Converted from Agisoft Metashape ASCII `.obj` + 8K/4K `.jpg` (with broken `.mtl` texture references in `mortar_shell.mtl` and `incindiary.mtl` fixed) into centered, smooth-normaled, self-contained binary glTF 2.0 (`.glb`) files with embedded 2048×2048 JPEG albedo textures and tuned metallic/roughness PBR factors (`metallicFactor: 0.38–0.45`, `roughnessFactor: 0.65–0.75`). Original vertex/triangle geometry preserved 100%.

| File | Format | Size | Tris | Textures | Preview | Visual Quality Notes |
| --- | --- | ---: | ---: | --- | --- | --- |
| `artillery_shell_scan.glb` | GLB 2.0 | 1.67 MB (1,754,020 B) | 65,416 | 1× 2K embedded albedo | `previews/artillery_shell_scan.png` | **A++** — Real cast-iron artillery projectile with machined driving bands and authentic dark-iron/rust patina. Note: scan lies tilted; rotate upright in engine if lining up vertically. |
| `mortar_shell_scan.glb` | GLB 2.0 | 4.18 MB (4,382,424 B) | 126,370 | 1× 2K embedded albedo | `previews/mortar_shell_scan.png` | **A++** — Real finned mortar bomb with tail gas-vent holes, nose fuze, and weathered iron/verdigris surface. |
| `aerial_bomb_100lb_scan.glb` | GLB 2.0 | 5.68 MB (5,958,996 B) | 190,248 | 1× 2K embedded albedo | `previews/aerial_bomb_100lb_scan.png` | **A++** — Real 100 lb aerial bomb body with suspension lugs, nose cavity, and heavy rust photogrammetry detail. |
| `incendiary_bomb_scan.glb` | GLB 2.0 | 5.51 MB (5,776,036 B) | 179,999 | 1× 2K embedded albedo | `previews/incendiary_bomb_scan.png` | **A+** — Real dented/battle-worn oxidized incendiary bomb casing; great for EOD, battlefield debris, or ordnance displays. |

*Citation note:* If publishing academic/derivative work, the authors request citing `Dahn et al., "An Acoustic and Optical Dataset for the Perception of Underwater Unexploded Ordnance (UXO)", OCEANS 2024 - Halifax, doi:10.1109/OCEANS55160.2024.10754316`.

---

### 2. `missiles/` — Air-to-Air Guided Missiles (0.71 MB)

Obtained unmodified from the audited open-source asset collection in [`Void0312Aurora/Echelon-Forge`](https://github.com/Void0312Aurora/Echelon-Forge/blob/main/examples/viz/web_viz/static/assets/missiles/ATTRIBUTION.md) (original Sketchfab CC-BY-4.0 exports).

| File | Title | Author | Source URL | License | Size | Tris | Textures | Preview | Quality Notes |
| --- | --- | --- | --- | --- | ---: | ---: | --- | --- | --- |
| `aim120_amraam.glb` | AIM-120 AMRAAM missile | RickSlash | https://sketchfab.com/3d-models/aim-120-amraam-missile-e52d37a110004e1480465bc6b0943ebc | **CC BY 4.0** | 0.19 MB (194,856 B) | 1,232 | 3 embedded PBR (baseColor, metallicRoughness, normal) | `previews/aim120_amraam.png` | **A++** — Clean, accurate AIM-120 AMRAAM with yellow/red warhead bands, stencils, and PBR maps. |
| `r77_aa_missile.glb` | Game Ready Low Poly R-77 | Mustafa.Garip | https://sketchfab.com/3d-models/game-ready-low-poly-r-77-0da27c5b53f24542843a4a423c59b96a | **CC BY 4.0** | 0.52 MB (547,576 B) | 2,510 | 3 embedded PBR | `previews/r77_aa_missile.png` | **A+** — Authentic Russian R-77 (AA-12 Adder) missile with signature lattice/grid tail fins. |

---

### 3. `ordnance_props/` — Photogrammetry Ordnance & Ammo Props (11.75 MB)

Source: **Poly Haven** (https://polyhaven.com/models) — **CC0 1.0 Universal (Public Domain)**. No attribution required (credited voluntarily).

| Folder / Main File | Asset | Source URL | License | Total Size | Tris | Textures | Preview | Quality Notes |
| --- | --- | --- | --- | ---: | ---: | --- | --- | --- |
| `ammo_box_polyhaven/ammo_box_2k.gltf` | Ammo Box | https://polyhaven.com/a/ammo_box | **CC0 1.0** | 4.73 MB (glTF + `.bin` + 3× 2K JPG) | 4,382 | 2K Albedo, Normal (GL), ARM | `previews/ammo_box_2k.png` | **S-Tier AAA** — Rusted 7.62mm military metal ammo can with latch, handle, and stenciling. All external URIs verified present. |
| `stick_grenade_polyhaven/stick_grenade_2k.gltf` | Stick Grenade | https://polyhaven.com/a/stick_grenade | **CC0 1.0** | 7.02 MB (glTF + `.bin` + 3× 2K JPG) | 4,612 | 2K Albedo, Normal (GL), ARM | `previews/stick_grenade_2k.png` | **S-Tier AAA** — High-detail photogrammetry wood-and-steel stick grenade (upgrades the V1 Sint-3D variant). All external URIs verified present. |

---

### 4. `c4_explosives/` — Timed Explosive Pack (0.25 MB)

| File | Title | Author | Source URL | License | Size | Tris | Textures | Preview | Quality Notes |
| --- | --- | --- | --- | --- | ---: | ---: | --- | --- | --- |
| `c4_jtoastie_ccby3.glb` | C4 | J-Toastie | https://poly.pizza/m/sDrFzJlbxy (via [`SifuInTheShell/Box3D_Demo`](https://github.com/SifuInTheShell/Box3D_Demo)) | **CC BY 3.0** | 0.25 MB (263,096 B) | 3,661 | 10 flat PBR materials (no image maps) | `previews/c4_jtoastie_ccby3.png` | **B- (Stylized Game-Ready)** — Clean silhouette with wrapped explosive blocks, duct-tape straps, LCD screen, numbered keypad, red trigger button, and curved wires. Included as best directly downloadable open-license C4; see `SKETCHFAB_REFERENCES.md` for photoreal PBR C4 alternatives that require a free Sketchfab account. |

---

## Already Included in V1 (`Complete_3D_Combat_Pack/02_Realistic_Weapons_Grenades_GLB/`)

Checked `inhabitants/sint-3d` (`packs/arsenal`, **CC BY 4.0**) — no new ordnance/explosive models exist beyond what V1 already contains. Not duplicated here to keep pack size lean:
- `demolition-charge.glb`
- `directional-mine.glb`
- `field-mortar.glb`
- `frag-grenade.glb`
- `flashbang.glb`
- `smoke-grenade.glb`
- `stick-grenade.glb`
- `bazooka.glb`, `rocket-launcher.glb`, `grenade-launcher.glb`, `ammo-crate.glb`, `hand-cannon.glb`

## Rejected / Excluded Candidates (Quality Control)

- `StarKnightt/counter-strike-in-browser` `c4.glb` (MIT) — **Removed** after visual inspection: blocky flat primitives with Z-fighting artifacts at frame corners.
- `polyfork.dev` `artillery-shell-0870bc` & `anti-tank-mine-4dde16` (CC BY 4.0) — **Excluded** after preview inspection: overly faceted/cartoon flat low-poly.
- `mint.gg` `solid-rocket-booster` (CC0) — **Excluded**: white civilian/NASA space booster, not tactical military ordnance.
- `3dmodelscc0.itch.io/free-cc0-guns-explosives-pack` (CC0) — Not downloaded due to Cloudflare bot-check gate on itch.io POST download endpoint (listed in `SKETCHFAB_REFERENCES.md` as a manual free download option).
