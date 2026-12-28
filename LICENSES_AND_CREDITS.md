# Consolidated Licenses & Credits (V1 + V2)

All 3D models in this repository come from open-license sources (CC0 1.0, CC BY 4.0, CC BY 3.0, BSD-3-Clause, US Gov Public Domain, MIT).

---

# Licenses and Credits

All 3D assets included in this bundle were legally downloaded from public open-license repositories (CC0, CC BY 4.0, MIT). Please keep this notice and follow the respective attribution requirements if you publish a project using CC BY assets.

## 1. `01_AAA_Weapons_PBR/`
- **Source**: [jaineil32624/AAA-Weapon-Pack](https://github.com/jaineil32624/AAA-Weapon-Pack)
- **Author**: Jaineil Rana (Jaking Company)
- **License**: 3D models, textures, and renders under **CC BY 4.0**; code/tools under **MIT** (full license saved as `01_AAA_Weapons_PBR/LICENSE_AAA_Weapon_Pack.txt`).

## 2. `02_Realistic_Weapons_Grenades_GLB/`
- **Source**: [inhabitants/sint-3d](https://github.com/inhabitants/sint-3d) (Arsenal pack)
- **License**: **CC BY 4.0** — commercial use allowed with attribution (full license saved as `02_Realistic_Weapons_Grenades_GLB/LICENSE_Sint3D_CC-BY-4.0.txt`).

## 3. `03_Characters_Mechs_Aliens_GLB/` & `04_Maps_And_Environments/Quaternius_Modular_Maps_GLB/`
- **Author**: Quaternius (https://quaternius.com)
- **Mirrors used**: [trebeljahr/quaternius-showcase](https://github.com/trebeljahr/quaternius-showcase) and [Touhid-HZ/shooter-asset-library](https://github.com/Touhid-HZ/shooter-asset-library)
- **License**: **CC0 1.0 Universal (Public Domain)** — free for personal and commercial use, no attribution required.

## 4. `03_Characters_Mechs_Aliens_GLB/SciFi_Helmets/` & `04_Maps_And_Environments/Sponza_Full_Map_glTF/`
- **Source**: [KhronosGroup/glTF-Sample-Assets](https://github.com/KhronosGroup/glTF-Sample-Assets)
  - **Sponza**: Crytek / Frank Meinl / Khronos Group (**CC BY 4.0** — see `Sponza_Full_Map_glTF/LICENSE.md`)
  - **DamagedHelmet**: Leonardo Carrion / Khronos Group (**CC BY 4.0**)
  - **SciFiHelmet & FlightHelmet**: Khronos Group Sample Assets (see Khronos repository licenses)

## 5. `04_Maps_And_Environments/PolyHaven_Fort_And_Jungle_CC0/`
- **Source**: [Poly Haven](https://polyhaven.com/models)
- **License**: **CC0 1.0 Universal (Public Domain)** — free for any purpose, no attribution required.

---

# Consolidated Licenses and Credits — Military Pack V2

All **80 assets** (**77 3D models**: 64 `.glb` + 13 `.gltf` PBR kits, plus **3 `.hdr` HDRIs**) in `Military_Pack_V2` come exclusively from open, permissive sources verified during packaging.

## License Summary

| License | Commercial Use | Attribution Required | Used By |
| --- | --- | --- | --- |
| **CC0 1.0 Universal (Public Domain)** | Yes | No (optional) | Mint.gg models (`01`, `02`, `04`), Poly Haven PBR models & HDRIs (`03`, `04`) |
| **US Gov Public Domain (NASA)** | Yes | No (optional) | NASA 3D Resources (`nasa_radome.glb`, `nasa_70m_dish.glb` in `04`) |
| **BSD-3-Clause** | Yes | Preserve copyright notice | DFKI UXO Dataset 2024 photogrammetry scans (`artillery_and_mortars/` in `03`) |
| **CC BY 4.0** | Yes | **Yes** | Sketchfab mirrors via `exusiaiwei/ba-sandbox`, `Void0312Aurora/Echelon-Forge`, `photozonegraphy-org/open-source`, `srcejon/sdrangel-3d-models`, and `inhabitants/sint-3d` |
| **CC BY 3.0** | Yes | **Yes** | `c4_jtoastie_ccby3.glb` by J-Toastie via Poly Pizza / `SifuInTheShell/Box3D_Demo` (`03`) |

## Quick Attribution Checklist (Required Assets Only)
- **Land Vehicles (`01_Land_Vehicles`, CC BY 4.0):** Muhamad Mirza Arrafi (M1A1 Abrams, T-90AM), 42manako (M2 Bradley, BMP-2, BTR-80, HMMWV M998A1, GAZ-2330 Tigr, M978 HEMTT), cenobyte (M1126 Stryker), Brout (Ural 4320); optimized mirrors by `exusiaiwei/ba-sandbox`.
- **Air & Sea Vehicles (`02_Air_Sea_Vehicles`, CC BY 4.0):** Muhamad Mirza Arrafi / `MirzaArrafiERV_45` (AH-64D Apache, F-16D Block 60), `42manako` (Mil Mi-35M), `helijah` (UH-60 Black Hawk), `Ford mondeo` (Su-25), Yi Tsung Lee / `WTigerTw` (DDG-51 USS Arleigh Burke), The Aesthetic Modeler / `racingrevved` (MQ-9 Reaper), `faintastic` (Shahed-136), `BlueMesh` (S9 Mini Drone).
- **Ordnance & C4 (`03_Ordnance_And_C4`):**
  - **BSD-3-Clause:** DFKI UXO Dataset 2024 — Dahn et al., OCEANS 2024, `doi:10.1109/OCEANS55160.2024.10754316` (`https://zenodo.org/records/13778485`).
  - **CC BY 4.0:** RickSlash (AIM-120 AMRAAM), Mustafa.Garip (R-77 AA Missile), via `Void0312Aurora/Echelon-Forge`.
  - **CC BY 3.0:** J-Toastie (C4 Explosive, `https://poly.pizza/m/sDrFzJlbxy`), via `SifuInTheShell/Box3D_Demo`.
- **Arctic Base Map (`04_Arctic_Base_Map`, CC BY 4.0):** Sint 3D / `inhabitants/sint-3d` (`sandbag_barricade.glb`).

---

## Folder: `01_Land_Vehicles/` — Land Vehicles & Armor (27 GLB models — 44.21 MB)

## Sources and Licenses — `01_Land_Vehicles`

**Total models:** 27 verified PBR `.glb` models (43.71 MB GLB total; ~44.3 MB including previews and docs).

### Technical Format Notes
- **Models `01–17` (Mint.gg — CC0 1.0 Universal):** Standard uncompressed binary glTF 2.0 (`.glb`) with **no required extensions**, 1 mesh / 1 material / 3 embedded PBR textures (~18.8k–20k triangles each). Opens directly in Blender, Godot, Unity, Unreal Engine 5, Three.js, Windows 3D Viewer, and offline WebGL viewers.
- **Models `18–27` (Sketchfab CC BY 4.0 via `exusiaiwei/ba-sandbox`):** Decimated & compressed PBR `.glb` files using official Khronos extensions: `EXT_meshopt_compression`, `EXT_texture_webp`, and `KHR_mesh_quantization`. Supported natively in **Blender 4.x+**, **Godot 4.x+**, **Unreal Engine 5**, **Unity (glTFast)**, and **Three.js (`MeshoptDecoder`)**. Full attribution to each original Sketchfab author is required under CC BY 4.0.
- **All previews** are stored in `previews/` with matching basenames (`.webp` for `01–17`, `.jpg` for `18–27`) and were visually inspected.

### Honest Gap Notes vs. Reference Images
1. **Ref 1 (Armored 4x4 SUV / MRAP with roof MG):** Strongly covered by `25_gaz2330_tigr_4x4.glb` (photorealistic, roof MG + bull bar + snorkel + spare tire), `01_armored_mrap_4x4_tan_turret.glb` (roof MG turret), `02_armored_tactical_suv_black.glb`, `03_swat_armored_mrap_4x4_black.glb`, `04_tactical_camo_4x4_suv.glb`, and `24_hmmwv_m998a1_humvee.glb`.
2. **Ref 2 (Heavy Sci-Fi Battle Tank, dark armor + orange glow):** Closest open direct downloads are `07_scifi_hover_battle_tank.glb` (sci-fi hover tank, blue glow), `08_scifi_spider_tank_mech.glb` (sci-fi spider mech), plus photorealistic tracked MBTs `18_m1a1_abrams_mbt.glb` and `19_t90am_mbt.glb`. See `SKETCHFAB_REFERENCES.md` for dedicated futuristic tracked sci-fi MBTs.
3. **Ref 3 (Desert Tactical Combat Buggy / LRV with roof MG):** Closest open direct downloads are `11_dune_buggy_rollcage.glb` (orange frame, no MG), `12_rock_crawler_tube_buggy.glb` (yellow hood, no MG), `13_military_open_4x4_jeep.glb`, and `14_military_utility_atv.glb`. No direct-download desert-tan combat buggy with a mounted roof .50 cal MG was available under open license without Sketchfab login — see `SKETCHFAB_REFERENCES.md`.
4. **Ref 4 (Military 6x6 MLRS / Rocket Launcher Truck):** Strong 6x6/8x8 military truck chassis included (`27_ural_4320_6x6_truck.glb`, `26_m978_hemtt_8x8_truck.glb`, `15_military_6x6_truck_rugged.glb`, `16_military_6x6_truck_cabover.glb`), plus `06_armored_security_6x6_grey.glb`. No direct-download 6x6 truck with an 8-tube MLRS rocket pod was available outside Sketchfab — see `SKETCHFAB_REFERENCES.md` for verified free CC BY M142 HIMARS / MLRS models.

---

### Part A: Mint.gg Models (CC0 1.0 Universal — Public Domain, No Attribution Required)

| File | Category | Author | License | Tris | Size | Source Page | Direct GLB | Quality Notes |
|---|---|---|---|---:|---:|---|---|---|
| `01_armored_mrap_4x4_tan_turret.glb` | Cat1_Armored_4x4_MRAP | Mint.gg | CC0 1.0 Universal | 19,980 | 2.17 MB | https://mint.gg/free-3d-models/military-utility-4x4 | https://mint.gg/free-3d-models/download/military-utility-4x4.glb | Clean realistic desert tan 4x4 MRAP with roof MG turret & light bar. Strong Ref 1 match (desert variant). Uncompressed standard GLB v2. |
| `02_armored_tactical_suv_black.glb` | Cat1_Armored_4x4_MRAP | Mint.gg | CC0 1.0 Universal | 19,086 | 2.02 MB | https://mint.gg/free-3d-models/armored-black-suv | https://mint.gg/free-3d-models/download/armored-black-suv.glb | Matte black armored tactical 4x4 SUV with bull bar, twin roof spotlights, roof rack. Strong Ref 1 match. Uncompressed standard GLB v2. |
| `03_swat_armored_mrap_4x4_black.glb` | Cat1_Armored_4x4_MRAP | Mint.gg | CC0 1.0 Universal | 19,444 | 2.23 MB | https://mint.gg/free-3d-models/swat-armored-truck | https://mint.gg/free-3d-models/download/swat-armored-truck.glb | Matte black armored 4x4 MRAP with roof turret ring hatch, bull bar, side steps & weathered edges. Strong Ref 1 match. Uncompressed standard GLB v2. |
| `04_tactical_camo_4x4_suv.glb` | Cat1_Armored_4x4_MRAP | Mint.gg | CC0 1.0 Universal | 19,024 | 2.14 MB | https://mint.gg/free-3d-models/camouflage-off-road-4x4 | https://mint.gg/free-3d-models/download/camouflage-off-road-4x4.glb | Woodland camo 4x4 tactical SUV with snorkel, winch, bull bar, LED bar, roof rack & spare tire. Strong Ref 1 match. Uncompressed standard GLB v2. |
| `05_armored_mrap_4x4_desert_rws.glb` | Cat1_Armored_4x4_MRAP | Mint.gg | CC0 1.0 Universal | 18,806 | 2.01 MB | https://mint.gg/free-3d-models/military-utility-truck | https://mint.gg/free-3d-models/download/military-utility-truck.glb | Desert tan armored 4x4 MRAP with remote weapon cupola & winch. Uncompressed standard GLB v2. |
| `06_armored_security_6x6_grey.glb` | Cat1_Armored_4x4_MRAP | Mint.gg | CC0 1.0 Universal | 19,306 | 2.61 MB | https://mint.gg/free-3d-models/armored-security-van | https://mint.gg/free-3d-models/download/armored-security-van.glb | Heavy grey 6x6 armored SWAT/troop transport truck with front winch. Uncompressed standard GLB v2. |
| `07_scifi_hover_battle_tank.glb` | Cat2_SciFi_Tanks_Armor | Mint.gg | CC0 1.0 Universal | 19,888 | 1.69 MB | https://mint.gg/free-3d-models/sci-fi-hover-tank | https://mint.gg/free-3d-models/download/sci-fi-hover-tank.glb | Futuristic sci-fi hover battle tank with main cannon, coax turret, side weapon pods & glowing blue thrusters. Closest direct-download sci-fi tank for Ref 2 (no tracks/orange glow). Uncompressed standard GLB v2. |
| `08_scifi_spider_tank_mech.glb` | Cat2_SciFi_Tanks_Armor | Mint.gg | CC0 1.0 Universal | 18,974 | 2.14 MB | https://mint.gg/free-3d-models/spider-tank-mech | https://mint.gg/free-3d-models/download/spider-tank-mech.glb | Olive armored sci-fi quad-leg spider tank walker mech with red sensor optic. Bonus sci-fi armor asset. Uncompressed standard GLB v2. |
| `09_tracked_battle_tank_olive.glb` | Cat2_SciFi_Tanks_Armor | Mint.gg | CC0 1.0 Universal | 19,532 | 2.25 MB | https://mint.gg/free-3d-models/vintage-world-war-tank | https://mint.gg/free-3d-models/download/vintage-world-war-tank.glb | Olive drab tracked vintage light battle tank. Uncompressed standard GLB v2. |
| `10_wheeled_8x8_apc_turret.glb` | Cat2_SciFi_Tanks_Armor | Mint.gg | CC0 1.0 Universal | 19,454 | 2.03 MB | https://mint.gg/free-3d-models/armored-personnel-carrier | https://mint.gg/free-3d-models/download/armored-personnel-carrier.glb | Olive green 8x8 wheeled armored personnel carrier (APC) with autocannon turret. Uncompressed standard GLB v2. |
| `11_dune_buggy_rollcage.glb` | Cat3_Combat_Buggies_LRV | Mint.gg | CC0 1.0 Universal | 19,052 | 2.02 MB | https://mint.gg/free-3d-models/orange-dune-buggy | https://mint.gg/free-3d-models/download/orange-dune-buggy.glb | Open tubular roll-cage dune buggy with bucket seats & wide tires. Closest direct-download buggy for Ref 3 (orange frame, no roof MG). Uncompressed standard GLB v2. |
| `12_rock_crawler_tube_buggy.glb` | Cat3_Combat_Buggies_LRV | Mint.gg | CC0 1.0 Universal | 19,222 | 2.01 MB | https://mint.gg/free-3d-models/rock-crawler-4x4 | https://mint.gg/free-3d-models/download/rock-crawler-4x4.glb | Open-suspension tube-chassis off-road buggy with winch & roll cage. Bonus Ref 3 variant (yellow hood, no roof MG). Uncompressed standard GLB v2. |
| `13_military_open_4x4_jeep.glb` | Cat3_Combat_Buggies_LRV | Mint.gg | CC0 1.0 Universal | 19,092 | 1.65 MB | https://mint.gg/free-3d-models/green-off-road-4x4 | https://mint.gg/free-3d-models/download/green-off-road-4x4.glb | Olive open-top tactical 4x4 jeep with roll cage, winch & rear spare tire. Uncompressed standard GLB v2. |
| `14_military_utility_atv.glb` | Cat3_Combat_Buggies_LRV | Mint.gg | CC0 1.0 Universal | 18,766 | 1.83 MB | https://mint.gg/free-3d-models/green-utility-atv | https://mint.gg/free-3d-models/download/green-utility-atv.glb | Olive tactical quad ATV with winch, bull bar & steel cargo racks. Uncompressed standard GLB v2. |
| `15_military_6x6_truck_rugged.glb` | Cat4_Military_6x6_Trucks | Mint.gg | CC0 1.0 Universal | 19,680 | 1.93 MB | https://mint.gg/free-3d-models/army-cargo-truck | https://mint.gg/free-3d-models/download/army-cargo-truck.glb | Olive green 6x6 heavy military cargo truck (classic rugged hood). Closest direct-download 6x6 truck chassis for Ref 4 (no MLRS pod). Uncompressed standard GLB v2. |
| `16_military_6x6_truck_cabover.glb` | Cat4_Military_6x6_Trucks | Mint.gg | CC0 1.0 Universal | 19,152 | 1.64 MB | https://mint.gg/free-3d-models/military-cargo-truck | https://mint.gg/free-3d-models/download/military-cargo-truck.glb | Olive green 6x6 cabover military transport truck. Uncompressed standard GLB v2. |
| `17_expedition_4x4_heavy_truck.glb` | Cat4_Military_6x6_Trucks | Mint.gg | CC0 1.0 Universal | 19,830 | 2.20 MB | https://mint.gg/free-3d-models/overland-expedition-truck | https://mint.gg/free-3d-models/download/overland-expedition-truck.glb | Heavy desert tan 4x4 expedition/command truck with snorkel, winch, bull bar & roof spares. Uncompressed standard GLB v2. |

### Part B: Photorealistic Military Vehicles (CC Attribution 4.0 — Credit Required)

Mirrored/optimized (decimated & meshopt/WebP compressed) from [`exusiaiwei/ba-sandbox`](https://github.com/exusiaiwei/ba-sandbox/blob/main/CREDITS.md). Original Sketchfab CC Attribution pages verified via Sketchfab public v3 API:

| File | Model Name | Author | License | Tris (GLB) | Size | Original Sketchfab URL | Mirror GLB URL | Quality Notes |
|---|---|---|---|---:|---:|---|---|---|
| `18_m1a1_abrams_mbt.glb` | M1A1 Abrams Main Battle Tank | Muhamad Mirza Arrafi | CC Attribution (https://api.sketchfab.com/v3/licenses/322a749bcfa841b29dff1e8a1bb74b0b) | 49,267 | 1.01 MB | https://sketchfab.com/3d-models/m1a1-abrams-main-battle-tank-1529f5d842cb4f578aa8cb672524f044 | https://raw.githubusercontent.com/exusiaiwei/ba-sandbox/main/public/models/tank_us.glb | Photorealistic AAA-grade M1A1 Abrams MBT with ERA armor, tracks, smoke launchers & roof MG. High-detail tracked tank! Compressed GLB (meshopt + WebP). |
| `19_t90am_mbt.glb` | Uralvagonzavod T-90AM Main Battle Tank | Muhamad Mirza Arrafi | CC Attribution (https://api.sketchfab.com/v3/licenses/322a749bcfa841b29dff1e8a1bb74b0b) | 19,383 | 0.80 MB | https://sketchfab.com/3d-models/uralvagonzavod-t-90am-main-battle-tank-619de9f0908e4c8395fe036ffe6e3884 | https://raw.githubusercontent.com/exusiaiwei/ba-sandbox/main/public/models/tank_ru.glb | Photorealistic AAA-grade Uralvagonzavod T-90AM MBT with camo, ERA armor & turret MG. High-detail tracked tank! Compressed GLB (meshopt + WebP). |
| `20_m2_bradley_ifv.glb` | M2 Bradley IFV | 42manako | CC Attribution (https://api.sketchfab.com/v3/licenses/322a749bcfa841b29dff1e8a1bb74b0b) | 15,694 | 0.54 MB | https://sketchfab.com/3d-models/m2-bradley-ifv-ab022158ab5f4fbfa55d4142db7595ab | https://raw.githubusercontent.com/exusiaiwei/ba-sandbox/main/public/models/ifv_us.glb | Photorealistic weathered M2 Bradley IFV with 25mm autocannon & TOW launcher. Compressed GLB (meshopt + WebP). |
| `21_bmp2_ifv.glb` | BMP-2 IFV | 42manako | CC Attribution (https://api.sketchfab.com/v3/licenses/322a749bcfa841b29dff1e8a1bb74b0b) | 16,988 | 1.10 MB | https://sketchfab.com/3d-models/bmp-2-a843e922897c499ca53e718235b3875a | https://raw.githubusercontent.com/exusiaiwei/ba-sandbox/main/public/models/ifv_ru.glb | Photorealistic BMP-2 IFV with desert/green camo, autocannon & ATGM. Compressed GLB (meshopt + WebP). |
| `22_m1126_stryker_8x8_icv.glb` | M1126 Stryker ICV | cenobyte | CC Attribution (https://api.sketchfab.com/v3/licenses/322a749bcfa841b29dff1e8a1bb74b0b) | 46,401 | 1.92 MB | https://sketchfab.com/3d-models/m1126-infantry-carrier-vehicle-b0c559a02c1842b0976a241c9a998360 | https://raw.githubusercontent.com/exusiaiwei/ba-sandbox/main/public/models/apc_us.glb | Hyper-detailed M1126 Stryker 8x8 ICV with sandbags, cargo net, spare tire & roof .50 cal M2 turret! Compressed GLB (meshopt + WebP). |
| `23_btr80_8x8_apc.glb` | BTR-80 APC | 42manako | CC Attribution (https://api.sketchfab.com/v3/licenses/322a749bcfa841b29dff1e8a1bb74b0b) | 13,989 | 0.44 MB | https://sketchfab.com/3d-models/btr-80-044fd9d120d74f2ca68eef451959fcb9 | https://raw.githubusercontent.com/exusiaiwei/ba-sandbox/main/public/models/apc_ru.glb | Photorealistic weathered BTR-80 8x8 APC with turret MG & cables. Compressed GLB (meshopt + WebP). |
| `24_hmmwv_m998a1_humvee.glb` | HMMWV M998A1 (soft top) | 42manako | CC Attribution (https://api.sketchfab.com/v3/licenses/322a749bcfa841b29dff1e8a1bb74b0b) | 14,016 | 0.55 MB | https://sketchfab.com/3d-models/hmmwv-m998a1-soft-top-ffbc4b053628413fb84acf5b89595d96 | https://raw.githubusercontent.com/exusiaiwei/ba-sandbox/main/public/models/light_us.glb | Photorealistic weathered desert Humvee HMMWV M998A1 (soft top). Strong Ref 1 match! Compressed GLB (meshopt + WebP). |
| `25_gaz2330_tigr_4x4.glb` | GAZ-2330 Tigr Armored 4x4 | 42manako | CC Attribution (https://api.sketchfab.com/v3/licenses/322a749bcfa841b29dff1e8a1bb74b0b) | 58,114 | 2.08 MB | https://sketchfab.com/3d-models/gaz-2330-tigr-2b3a105cf2f64046ac19977ce35c1a5e | https://raw.githubusercontent.com/exusiaiwei/ba-sandbox/main/public/models/light_ru.glb | Photorealistic armored tactical 4x4 (GAZ-2330 Tigr) with ROOF MG, snorkel, bull bar, spare tire & camo! Best direct match to Ref 1! Compressed GLB (meshopt + WebP). |
| `26_m978_hemtt_8x8_truck.glb` | M978 HEMTT 8x8 Tactical Truck | 42manako | CC Attribution (https://api.sketchfab.com/v3/licenses/322a749bcfa841b29dff1e8a1bb74b0b) | 8,477 | 0.46 MB | https://sketchfab.com/3d-models/m978-hemtt-d1a986c5d7f34d9eb027e612502c4874 | https://raw.githubusercontent.com/exusiaiwei/ba-sandbox/main/public/models/truck_us.glb | Photorealistic weathered desert M978 HEMTT 8x8 heavy tactical truck. Strong Ref 4-class heavy chassis! Compressed GLB (meshopt + WebP). |
| `27_ural_4320_6x6_truck.glb` | Ural 4320 6x6 Military Truck | Brout | CC Attribution (https://api.sketchfab.com/v3/licenses/322a749bcfa841b29dff1e8a1bb74b0b) | 8,492 | 0.23 MB | https://sketchfab.com/3d-models/ural-4320-f953c51a5dbc4a15949f4dcc0905c4e8 | https://raw.githubusercontent.com/exusiaiwei/ba-sandbox/main/public/models/truck_ru.glb | Photorealistic weathered olive Ural 4320 6x6 military cargo truck. Strong Ref 4-class 6x6 chassis! Compressed GLB (meshopt + WebP). |

### Required Attribution Summary (CC BY 4.0 Models `18–27`)
- **Muhamad Mirza Arrafi**: *M1A1 Abrams Main Battle Tank*, *Uralvagonzavod T-90AM Main Battle Tank* (CC Attribution)
- **42manako**: *M2 Bradley IFV*, *BMP-2*, *BTR-80*, *HMMWV M998A1 (soft top)*, *GAZ-2330 Tigr*, *M978 HEMTT* (CC Attribution)
- **cenobyte**: *M1126 Infantry Carrier Vehicle* (CC Attribution)
- **Brout**: *Ural 4320* (CC Attribution)
- Optimized GLB mirror packaging: `exusiaiwei/ba-sandbox` on GitHub.

---

## Folder: `02_Air_Sea_Vehicles/` — Air, Sea & Drone Vehicles (13 GLB models — 24.34 MB)

## Sources & Licenses — `02_Air_Sea_Vehicles`

All 13 3D models in this folder are genuine, valid binary glTF 2.0 (`.glb`) files, individually rendered in headless Chrome + Three.js and visually inspected via `view_file` (`previews/*.png`). Every model uses a permissive open license (**CC BY 4.0** or **CC0 1.0 Universal**) allowing personal and commercial use (retain attribution for CC BY 4.0 assets).

**Total Folder Size:** ~25 MB (13 GLBs + 13 rendered PNG previews + docs) — well under the ~80 MB budget.

---

### 1. Stealth / Attack Helicopters & Strike Aircraft (Ref Image 1)

| File | Original Title & Author | License | Format & Size | Geometry / Textures | Source URL (Download Mirror & Original) | Notes & Extensions |
| --- | --- | --- | --- | --- | --- | --- |
| `AH64D_Apache_CCBY4.glb` | **Boeing AH-64D Apache Combat Helicopter** by Muhamad Mirza Arrafi (`MirzaArrafiERV_45`) | CC BY 4.0 | GLB, 1.19 MB (1,249,880 B) | 13,994 tris, 6 meshes, 6 mats, 7 WebP PBR imgs | Mirror: `https://github.com/exusiaiwei/ba-sandbox/raw/main/public/models/heli_us.glb`<br>Original: `https://sketchfab.com/3d-models/boeing-ah-64d-apache-combat-helicopter-c3b58008c46b45048fdd7dd283a3c8c8` | **Hero Match #1.** Tandem cockpit, nose 30mm gun & optics, Longbow radar, Hellfires & rocket pods, weathered military camo PBR. Uses `EXT_meshopt_compression`, `EXT_texture_webp`, `KHR_materials_specular`, `KHR_mesh_quantization` (supported in Blender 4+, Godot 4, Unity glTFast, Unreal 5, Three.js w/ MeshoptDecoder). SHA-256: `081e348faf699757…` |
| `Mil_Mi35M_CCBY4.glb` | **Russian Mil Mi-35M** by `42manako` | CC BY 4.0 | GLB, 0.92 MB (968,960 B) | 41,333 tris, 9 meshes, 9 mats, 9 WebP PBR imgs | Mirror: `https://github.com/exusiaiwei/ba-sandbox/raw/main/public/models/heli_ru.glb`<br>Original: `https://sketchfab.com/3d-models/russian-mil-mi-35m-cf353814ef14488599336f752b85d5d4` | **Hero Match #1B.** Dark charcoal tactical livery matching the stealth aesthetic, tandem bubble cockpit, chin turret, stub wings w/ ATGM racks, 4-blade X tail rotor. Uses `EXT_meshopt_compression`, `EXT_texture_webp`, `KHR_materials_specular`, `KHR_mesh_quantization`. SHA-256: `36aa9836ea87da5d…` |
| `UH60_BlackHawk_CCBY4.glb` | **Sikorsky UH-60 Black Hawk** by `helijah` | CC BY 4.0 | GLB, 3.10 MB (3,245,704 B) | 85,604 tris, 48 meshes, 37 mats, 31 WebP PBR imgs | Mirror: `https://github.com/photozonegraphy-org/open-source/raw/main/aerozone-gunnership/assets/uh60.glb`<br>Original: `https://sketchfab.com/3d-models/sikorsky-uh-60-black-hawk-ee81eb66006b4d8980d0cf9ff6304b69` | Ultra-high-detail olive-drab military assault/transport helicopter with detailed cockpit windows, landing gear, and red/white rotor tips. Uses `EXT_texture_webp`. SHA-256: `388f9b82849a7dfe…` |
| `F16D_Block60_CCBY4.glb` | **General Dynamics F-16D Block 60** by Muhamad Mirza Arrafi (`MirzaArrafiERV_45`) | CC BY 4.0 | GLB, 2.06 MB (2,163,100 B) | 35,048 tris, 18 meshes, 18 mats, 18 WebP PBR imgs | Mirror: `https://github.com/exusiaiwei/ba-sandbox/raw/main/public/models/jet_us.glb`<br>Original: `https://sketchfab.com/3d-models/general-dynamics-f-16d-block-60-ea8edb08d79e4eafa9c794c581f88cf3` | Bonus air-support multirole fighter loaded with conformal fuel tanks, AIM-120/AIM-9 missiles, bombs & targeting pod. Uses `EXT_meshopt_compression`, `EXT_texture_webp`, `KHR_materials_emissive_strength`, `KHR_mesh_quantization`. SHA-256: `13d1cce6014a59a5…` |
| `Su25_Frogfoot_CCBY4.glb` | **Su-25** by `Ford mondeo` | CC BY 4.0 | GLB, 0.28 MB (296,636 B) | 13,998 tris, 2 meshes, 2 mats, 2 WebP PBR imgs | Mirror: `https://github.com/exusiaiwei/ba-sandbox/raw/main/public/models/jet_ru.glb`<br>Original: `https://sketchfab.com/3d-models/su-25-88b71eb848cf4418a95dff497c07cefc` | Bonus close-air-support attack jet with crisp woodland/arctic camouflage PBR and 10 wing hardpoints. Uses `EXT_meshopt_compression`, `EXT_texture_webp`, `KHR_mesh_quantization`. SHA-256: `26d0f8edb1406f9f…` |

---

### 2. Naval Warship, Amphibious Craft & Patrol Cutter (Ref Image 2)

| File | Original Title & Author | License | Format & Size | Geometry / Textures | Source URL (Download Mirror & Original) | Notes & Extensions |
| --- | --- | --- | --- | --- | --- | --- |
| `USS_ArleighBurke_DDG51_CCBY4.glb` | **1:1 Low poly US NAVY DDG-51 USS Arleigh Burke.** by Yi Tsung Lee / `WTigerTw` | CC BY 4.0 | GLB, 4.47 MB (4,683,556 B) | 49,381 tris, 6 meshes, 5 mats, 14 PBR imgs | Mirror: `https://github.com/Void0312Aurora/Echelon-Forge/raw/main/examples/viz/web_viz/static/assets/naval/ddg51.glb`<br>Original: `https://sketchfab.com/3d-models/11-low-poly-us-navy-ddg-51-uss-arleigh-burke-17be09c31c6047e4a5969b68c29eba03` | **Hero Naval Asset.** Full Aegis destroyer with SPY-1 radar panels, VLS cells, 5-inch gun turret, CIWS, helipad & red anti-fouling lower hull. Standard glTF 2.0 (no compression exts). SHA-256: `3c145961043ecae9…` |
| `Amphibious_Landing_Craft_CC0.glb` | **Amphibious Landing Craft** by Mint.gg | CC0 1.0 Universal | GLB, 2.36 MB (2,471,588 B) | 18,770 tris, 1 mesh, 1 mat, 3 embedded PBR imgs | `https://mint.gg/free-3d-models/amphibious-landing-craft` | Closest CC0 amphibious assault boat silhouette — gray LCU hull with forward bow loading ramp, pilothouse bridge, radar mast, safety railings & bow winches/turrets. Watertight static mesh. Standard glTF 2.0. SHA-256: `facf3b373881a4e7…` |
| `Patrol_Cutter_CC0.glb` | **Coast Guard Cutter** by Mint.gg | CC0 1.0 Universal | GLB, 2.32 MB (2,429,160 B) | 19,978 tris, 1 mesh, 1 mat, 3 embedded PBR imgs | `https://mint.gg/free-3d-models/coast-guard-cutter` | Naval patrol cutter with bow turret, multi-tier radar mast, aft helipad, and dark deck. Easy to recolor in Blender to dark navy/orange livery to echo Ref Image 2. Standard glTF 2.0. SHA-256: `a27a2ace2b181784…` |

*(Honest Note on Ref Image 2: The futuristic tracked amphibious armored gunboat concept art combining tank tracks + naval hull + main tank turret does not have an exact public CC0/CC BY free 3D match. See `SKETCHFAB_REFERENCES.md` for additional Sketchfab CC BY 4.0 assault/patrol boat links.)*

---

### 3. FPV Combat Drones & Military UAVs (Ref Image 3)

| File | Original Title & Author | License | Format & Size | Geometry / Textures | Source URL (Download Mirror & Original) | Notes & Extensions |
| --- | --- | --- | --- | --- | --- | --- |
| `FPV_Quadcopter_Drone_CC0.glb` | **Racing FPV Drone** by Mint.gg | CC0 1.0 Universal | GLB, 1.68 MB (1,762,708 B) | 19,650 tris, 1 mesh, 1 mat, 3 embedded PBR imgs | `https://mint.gg/free-3d-models/racing-fpv-drone` | **Closest CC0 FPV Quadcopter Match.** Carbon-style X frame, top-mounted LiPo battery + strap, dual antennas, front FPV camera, 4 brushless motors & tri-blade props. *Note:* No mortar bomb slung underneath (can be kitbashed with ordnance from `03_Ordnance_And_C4/`); bright props can be darkened/recolored. Standard glTF 2.0. SHA-256: `a61c3d928341f806…` |
| `Cinewhoop_FPV_Drone_CC0.glb` | **Cinewhoop FPV Drone** by Mint.gg | CC0 1.0 Universal | GLB, 1.76 MB (1,849,376 B) | 19,888 tris, 1 mesh, 1 mat, 3 embedded PBR imgs | `https://mint.gg/free-3d-models/cinewhoop-fpv-drone` | Matte-black tactical frame + vibrant orange prop ducts matching Ref Image 3's black/orange color scheme, top action camera & strapped LiPo battery. Standard glTF 2.0. SHA-256: `455b2e093359ac48…` |
| `MQ9_Reaper_GameReady_CCBY4.glb` | **MQ-9 Reaper Drone – Game Ready Military Asset** by The Aesthetic Modeler (`racingrevved`) | CC BY 4.0 | GLB, 0.63 MB (656,748 B) | 11,420 tris, 18 meshes, 7 mats | Mirror: `https://github.com/Void0312Aurora/Echelon-Forge/raw/main/examples/viz/web_viz/static/assets/uav/mq9_reaper_game_ready_aesthetic_modeler.glb`<br>Original: `https://sketchfab.com/3d-models/mq-9-reaper-drone-game-ready-military-asset-a02057e7401a4f4ea130cb75cc73d8cb` | Crisp human-modeled armed reconnaissance UAV (landing gear, V-tail, pusher prop, separate mesh parts). Standard glTF 2.0. SHA-256: `567500348be65eda…` |
| `Shahed136_CombatUAV_CCBY4.glb` | **Shahed 136** by `faintastic` | CC BY 4.0 | GLB, 2.38 MB (2,493,172 B) | 41,790 tris, 11 meshes, 11 mats | Mirror: `https://github.com/Void0312Aurora/Echelon-Forge/raw/main/examples/viz/web_viz/static/assets/uav/shahed_136_faintastic18.glb`<br>Original: `https://sketchfab.com/3d-models/shahed-136-bc8754128c9d48c48baadeff1db8f0c7` | High-detail delta-wing combat loitering munition with exposed rear engine & wooden/orange pusher propeller. Standard glTF 2.0. SHA-256: `212734441cfb23f7…` |
| `S9_Mini_Drone_CCBY4.glb` | **S9 Mini Drone** by `BlueMesh` | CC BY 4.0 | GLB, 0.14 MB (146,392 B) | 6,232 tris, 16 meshes, 8 mats, 1 img | Mirror: `https://github.com/srcejon/sdrangel-3d-models/raw/main/drone.glb`<br>Original: `https://skfb.ly/6zyDP` | Compact micro-quadcopter recon drone. Uses `KHR_draco_mesh_compression` (supported in Blender 4+, Godot 4, Unity glTFast, Three.js w/ DRACOLoader). SHA-256: `f3b1beb053185cb6…` |

---

### Rejected Candidates (Visual & Quality Control)
The following were inspected and **intentionally excluded**:
- Mint.gg `attack-helicopter` (AI artifact: detached/floating rotor tip)
- Mint.gg `black-military-submarine` (AI artifact: propellers on both bow and stern)
- Mint.gg `police-patrol-boat` & `coaxial-rotor-helicopter` (civilian white/orange styles)
- `USS_Nimitz_Carrier_CCBY4.glb` from `stealth-mission-89` (baked blue glide-slope debug lines & untextured flat white palette)
- `F16C_Falcon_CCBY4.glb` & `Helicopter_SDRangel_CCBY4.glb` (failed headless WebGL preview render; superseded by superior AH-64D, Mi-35M, UH-60, and F-16D Block 60)
- `Quadcopter_AMVLab_CCBY4.glb` (civilian white delivery drone with yellow parcel box)
- `Aaa2122/FPV-Viewver/fpv.glb` (no LICENSE file in repo — excluded to preserve strict open-license compliance)

---

## Folder: `03_Ordnance_And_C4/` — Ordnance, Missiles & C4 (7 GLB + 2 glTF 2K kits — 30.15 MB)

## Sources and Licenses — `03_Ordnance_And_C4`

All downloaded assets in this folder use verified open licenses (**CC0 1.0**, **CC BY 4.0**, **CC BY 3.0**, or **BSD-3-Clause**). Every model was header-validated (GLB magic/version/length/JSON chunk; glTF JSON + all referenced `.bin` and texture URIs present) and visually inspected via rendered Three.js studio previews in `previews/`.

**Total folder size:** ~31 MB (9 unique 3D models, 0 validation errors).

---

### Downloaded Models

#### 1. `artillery_and_mortars/` — Real-World Photogrammetry Munition Scans (17.04 MB)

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

#### 2. `missiles/` — Air-to-Air Guided Missiles (0.71 MB)

Obtained unmodified from the audited open-source asset collection in [`Void0312Aurora/Echelon-Forge`](https://github.com/Void0312Aurora/Echelon-Forge/blob/main/examples/viz/web_viz/static/assets/missiles/ATTRIBUTION.md) (original Sketchfab CC-BY-4.0 exports).

| File | Title | Author | Source URL | License | Size | Tris | Textures | Preview | Quality Notes |
| --- | --- | --- | --- | --- | ---: | ---: | --- | --- | --- |
| `aim120_amraam.glb` | AIM-120 AMRAAM missile | RickSlash | https://sketchfab.com/3d-models/aim-120-amraam-missile-e52d37a110004e1480465bc6b0943ebc | **CC BY 4.0** | 0.19 MB (194,856 B) | 1,232 | 3 embedded PBR (baseColor, metallicRoughness, normal) | `previews/aim120_amraam.png` | **A++** — Clean, accurate AIM-120 AMRAAM with yellow/red warhead bands, stencils, and PBR maps. |
| `r77_aa_missile.glb` | Game Ready Low Poly R-77 | Mustafa.Garip | https://sketchfab.com/3d-models/game-ready-low-poly-r-77-0da27c5b53f24542843a4a423c59b96a | **CC BY 4.0** | 0.52 MB (547,576 B) | 2,510 | 3 embedded PBR | `previews/r77_aa_missile.png` | **A+** — Authentic Russian R-77 (AA-12 Adder) missile with signature lattice/grid tail fins. |

---

#### 3. `ordnance_props/` — Photogrammetry Ordnance & Ammo Props (11.75 MB)

Source: **Poly Haven** (https://polyhaven.com/models) — **CC0 1.0 Universal (Public Domain)**. No attribution required (credited voluntarily).

| Folder / Main File | Asset | Source URL | License | Total Size | Tris | Textures | Preview | Quality Notes |
| --- | --- | --- | --- | ---: | ---: | --- | --- | --- |
| `ammo_box_polyhaven/ammo_box_2k.gltf` | Ammo Box | https://polyhaven.com/a/ammo_box | **CC0 1.0** | 4.73 MB (glTF + `.bin` + 3× 2K JPG) | 4,382 | 2K Albedo, Normal (GL), ARM | `previews/ammo_box_2k.png` | **S-Tier AAA** — Rusted 7.62mm military metal ammo can with latch, handle, and stenciling. All external URIs verified present. |
| `stick_grenade_polyhaven/stick_grenade_2k.gltf` | Stick Grenade | https://polyhaven.com/a/stick_grenade | **CC0 1.0** | 7.02 MB (glTF + `.bin` + 3× 2K JPG) | 4,612 | 2K Albedo, Normal (GL), ARM | `previews/stick_grenade_2k.png` | **S-Tier AAA** — High-detail photogrammetry wood-and-steel stick grenade (upgrades the V1 Sint-3D variant). All external URIs verified present. |

---

#### 4. `c4_explosives/` — Timed Explosive Pack (0.25 MB)

| File | Title | Author | Source URL | License | Size | Tris | Textures | Preview | Quality Notes |
| --- | --- | --- | --- | --- | ---: | ---: | --- | --- | --- |
| `c4_jtoastie_ccby3.glb` | C4 | J-Toastie | https://poly.pizza/m/sDrFzJlbxy (via [`SifuInTheShell/Box3D_Demo`](https://github.com/SifuInTheShell/Box3D_Demo)) | **CC BY 3.0** | 0.25 MB (263,096 B) | 3,661 | 10 flat PBR materials (no image maps) | `previews/c4_jtoastie_ccby3.png` | **B- (Stylized Game-Ready)** — Clean silhouette with wrapped explosive blocks, duct-tape straps, LCD screen, numbered keypad, red trigger button, and curved wires. Included as best directly downloadable open-license C4; see `SKETCHFAB_REFERENCES.md` for photoreal PBR C4 alternatives that require a free Sketchfab account. |

---

### Already Included in V1 (`Complete_3D_Combat_Pack/02_Realistic_Weapons_Grenades_GLB/`)

Checked `inhabitants/sint-3d` (`packs/arsenal`, **CC BY 4.0**) — no new ordnance/explosive models exist beyond what V1 already contains. Not duplicated here to keep pack size lean:
- `demolition-charge.glb`
- `directional-mine.glb`
- `field-mortar.glb`
- `frag-grenade.glb`
- `flashbang.glb`
- `smoke-grenade.glb`
- `stick-grenade.glb`
- `bazooka.glb`, `rocket-launcher.glb`, `grenade-launcher.glb`, `ammo-crate.glb`, `hand-cannon.glb`

### Rejected / Excluded Candidates (Quality Control)

- `StarKnightt/counter-strike-in-browser` `c4.glb` (MIT) — **Removed** after visual inspection: blocky flat primitives with Z-fighting artifacts at frame corners.
- `polyfork.dev` `artillery-shell-0870bc` & `anti-tank-mine-4dde16` (CC BY 4.0) — **Excluded** after preview inspection: overly faceted/cartoon flat low-poly.
- `mint.gg` `solid-rocket-booster` (CC0) — **Excluded**: white civilian/NASA space booster, not tactical military ordnance.
- `3dmodelscc0.itch.io/free-cc0-guns-explosives-pack` (CC0) — Not downloaded due to Cloudflare bot-check gate on itch.io POST download endpoint (listed in `SKETCHFAB_REFERENCES.md` as a manual free download option).

---

## Folder: `04_Arctic_Base_Map/` — Arctic Military Base Map & HDRIs (17 GLB + 11 glTF 1K kits + 3 HDRIs — 78.37 MB)

## Sources and Licenses — `04_Arctic_Base_Map`

All assets in this folder are **free, open-license (CC0 1.0 / Public Domain / CC BY 4.0)**, verified for real 3D binary/JSON headers, complete external `.bin` & PBR texture dependencies, and visually inspected via official preview renders.

Total folder size: **~79 MB** (**31 assets**: 17 PBR `.glb` models, 11 photogrammetry PBR `.gltf` model kits, 3 snowy/Arctic `.hdr` HDRIs + `previews/`).

> **Note on Credit:** CC0 1.0 and NASA Public Domain assets require no attribution (credit appreciated). Only **`sandbag_barricade.glb`** (`inhabitants/sint-3d`) is **CC BY 4.0** and requires a single-line attribution (`Sint 3D — https://github.com/inhabitants/sint-3d`).

### 1. Single-File PBR `.glb` Models (`models/`)

| File | Description | Source URL | Author | License | Format | Size | Quality Notes |
|---|---|---|---|---|---|---:|---|
| `aircraft_hangar.glb` | Arched military hangar w/ open blast doors & lit interior | https://mint.gg/free-3d-models/aircraft-hangar/ | mint.gg | CC0 1.0 Universal | GLB (embedded PBR) | 2.67 MB | 19,970 tris, 3 PBR textures — strong hero match to reference hangar |
| `quonset_hut_garage.glb` | Corrugated steel arched Quonset military garage | https://mint.gg/free-3d-models/quonset-hut-garage/ | mint.gg | CC0 1.0 Universal | GLB (embedded PBR) | 2.50 MB | 19,024 tris, weathered steel ribs & side door |
| `concrete_bunker.glb` | Reinforced concrete pillbox bunker w/ blast door & slit | https://mint.gg/free-3d-models/concrete-bunker/ | mint.gg | CC0 1.0 Universal | GLB (embedded PBR) | 1.89 MB | 19,706 tris, mossy/weathered concrete & steel door |
| `army_base_compound.glb` | Fortified military base w/ watchtower & perimeter wall | https://mint.gg/free-3d-models/army-base/ | mint.gg | CC0 1.0 Universal | GLB (embedded PBR) | 3.43 MB | 19,810 tris, compound layout with elevated watchtower |
| `military_checkpoint.glb` | Guard checkpoint w/ concrete wall, booth & lamp post | https://mint.gg/free-3d-models/military-checkpoint/ | mint.gg | CC0 1.0 Universal | GLB (embedded PBR) | 2.76 MB | 18,734 tris, entrance security prop |
| `military_barracks.glb` | Olive-drab military barracks building | https://mint.gg/free-3d-models/military-barracks-building/ | mint.gg | CC0 1.0 Universal | GLB (embedded PBR) | 1.85 MB | 19,032 tris, antenna roof detail & sandbags |
| `airport_control_tower.glb` | Elevated control / observation tower w/ top radome | https://mint.gg/free-3d-models/airport-control-tower/ | mint.gg | CC0 1.0 Universal | GLB (embedded PBR) | 2.15 MB | 19,166 tris, strong base tower silhouette |
| `arctic_office_container.glb` | White modular Arctic outpost office container w/ stairs | https://mint.gg/free-3d-models/construction-site-office-container/ | mint.gg | CC0 1.0 Universal | GLB (embedded PBR) | 2.04 MB | 18,892 tris, clean cold-weather outpost module |
| `crawler_crane.glb` | Red lattice boom crawler crane | https://mint.gg/free-3d-models/crawler-crane/ | mint.gg | CC0 1.0 Universal | GLB (embedded PBR) | 2.77 MB | 18,912 tris, matches central yard crane in reference |
| `weather_station.glb` | Arctic meteorological mast w/ solar panel & anemometer | https://mint.gg/free-3d-models/weather-station/ | mint.gg | CC0 1.0 Universal | GLB (embedded PBR) | 2.16 MB | 19,822 tris, crisp Arctic base scientific prop |
| `shipping_container_40ft_red.glb` | 40ft corrugated red shipping container | https://mint.gg/free-3d-models/40-foot-shipping-container/ | mint.gg | CC0 1.0 Universal | GLB (embedded PBR) | 2.15 MB | 18,664 tris, weathered industrial red cargo container |
| `shipping_container_blue.glb` | Standard corrugated blue shipping container | https://mint.gg/free-3d-models/shipping-container/ | mint.gg | CC0 1.0 Universal | GLB (embedded PBR) | 1.80 MB | 19,178 tris, realistic locking bars & weathered paint |
| `shipping_container_open_green.glb` | Open green shipping container (fillable interior) | https://mint.gg/free-3d-models/open-shipping-container/ | mint.gg | CC0 1.0 Universal | GLB (embedded PBR) | 1.55 MB | 19,342 tris, open doors for staging crates/barrels |
| `portable_light_tower.glb` | Towable telescoping floodlight / searchlight tower | https://mint.gg/free-3d-models/portable-light-tower/ | mint.gg | CC0 1.0 Universal | GLB (embedded PBR) | 2.18 MB | 18,874 tris, industrial yellow wheeled light tower |
| `nasa_radome.glb` | Geodesic white radar dome (radome) on cylindrical base | https://github.com/nasa/NASA-3D-Resources/tree/master/3D%20Models/Radome | NASA | Public Domain (US Gov) | GLB (embedded textures) | 0.82 MB | Authentic NASA engineering mesh — ridge radome match |
| `nasa_70m_dish.glb` | 70-meter parabolic truss deep-space / radar dish | https://github.com/nasa/NASA-3D-Resources/tree/master/3D%20Models/70-meter%20Dish | NASA | Public Domain (US Gov) | GLB (embedded textures) | 2.22 MB | Highly detailed steel truss dish structure |
| `sandbag_barricade.glb` | Weathered burlap sandbag defensive wall | https://github.com/inhabitants/sint-3d/blob/main/packs/arsenal/models/sandbag-barricade.glb | Sint 3D (`inhabitants`) | CC BY 4.0 | GLB (embedded PBR) | 3.32 MB | High-detail PBR fabric seams & creases |

### 2. Photogrammetry PBR `.gltf` Model Kits (`polyhaven/<id>/`)

All Poly Haven models are **1k `.gltf` + `.bin` + `textures/*.jpg`** (all external URIs verified present on disk).

| Folder | Main File | Source URL | Author(s) | License | Size | Quality Notes |
|---|---|---|---|---|---:|---|
| `polyhaven/modular_chainlink_fence/` | `modular_chainlink_fence_1k.gltf` | https://polyhaven.com/a/modular_chainlink_fence | James Ray Cock, Amal Kumar | CC0 1.0 | 7.29 MB | Studio modular chain-link security fence panels & posts (6 maps) |
| `polyhaven/concrete_road_barrier/` | `concrete_road_barrier_1k.gltf` | https://polyhaven.com/a/concrete_road_barrier | Amal Kumar | CC0 1.0 | 3.75 MB | Photogrammetry striped weathered concrete Jersey barrier |
| `polyhaven/portable_searchlight/` | `portable_searchlight_1k.gltf` | https://polyhaven.com/a/portable_searchlight | Elijah Cragg | CC0 1.0 | 1.93 MB | Olive military handheld/mounted searchlight w/ chrome reflector (4 maps) |
| `polyhaven/Barrel_01/` | `Barrel_01_1k.gltf` | https://polyhaven.com/a/Barrel_01 | Jorge Camacho | CC0 1.0 | 0.69 MB | Weathered red hazard steel oil drum |
| `polyhaven/barrel_03/` | `barrel_03_1k.gltf` | https://polyhaven.com/a/barrel_03 | Serhii Khromov | CC0 1.0 | 0.57 MB | Weathered blue painted steel fuel/oil drum |
| `polyhaven/old_military_crate/` | `old_military_crate_1k.gltf` | https://polyhaven.com/a/old_military_crate | Jack Mavar | CC0 1.0 | 2.50 MB | Olive drab weathered military supply crate (open & closed) |
| `polyhaven/wooden_military_crate/` | `wooden_military_crate_1k.gltf` | https://polyhaven.com/a/wooden_military_crate | Prabhjinder Singh | CC0 1.0 | 3.05 MB | Stenciled heavy wooden military crate w/ steel latches |
| `polyhaven/ammo_box/` | `ammo_box_1k.gltf` | https://polyhaven.com/a/ammo_box | DanKit | CC0 1.0 | 1.47 MB | Steel 7.62mm olive military ammo box |
| `polyhaven/portable_generator/` | `portable_generator_1k.gltf` | https://polyhaven.com/a/portable_generator | James Ray Cock | CC0 1.0 | 3.43 MB | Industrial EN2500 yellow field generator (5 maps) |
| `polyhaven/metal_jerrycan_green/` | `metal_jerrycan_green_1k.gltf` | https://polyhaven.com/a/metal_jerrycan_green | Ulan Cabanilla | CC0 1.0 | 2.66 MB | Scratched olive military steel jerrycan |
| `polyhaven/mountainside/` | `mountainside_1k.gltf` | https://polyhaven.com/a/mountainside | Dario Barresi, Rico Cilliers | CC0 1.0 | 7.39 MB | Massive photogrammetry cliff/mountain rock face (pair w/ snow shader/mask) |

### 3. Snowy / Arctic Twilight HDRIs (`hdri/`)

| File | Source URL | Author | License | Format | Size | Mood / Use |
|---|---|---|---|---|---|---|
| `winter_lake_01_1k.hdr` | https://polyhaven.com/a/winter_lake_01 | Sergej Majboroda | CC0 1.0 | 1k Radiance `.hdr` | 1.50 MB | Cold blue-orange twilight horizon over frozen lake — best match to reference |
| `snow_field_2_1k.hdr` | https://polyhaven.com/a/snow_field_2 | Sergej Majboroda | CC0 1.0 | 1k Radiance `.hdr` | 1.44 MB | Stormy overcast Arctic snowfield sky & ambient fill |
| `pylons_1k.hdr` | https://polyhaven.com/a/pylons | Sergej Majboroda | CC0 1.0 | 1k Radiance `.hdr` | 1.67 MB | Snow-covered abandoned concrete structure — great for bunker/hangar reflections |

### Quality Selection Notes
- **Excluded after visual inspection:** `sint-3d/snow-fort.glb` (cartoonish toy castle), `quaternius` 4–7 KB roof radar/antenna (too minimal/low-poly), `mint.gg/valley-glacier-model` & `iceberg-model` (blocky blue cubes), `mint.gg/steel-drum` (musical steelpan drum instead of oil barrel), `mint.gg/galvanized-chain-link-fence` (artifacted lattice — replaced with Poly Haven photogrammetry `modular_chainlink_fence`), `mint.gg/low-poly-wooden-watchtower` (medieval wooden style), `polyhaven/modular_fort_01` (medieval stone), `polyhaven/modular_factory_facade` (red brick).
- **Snow cliff tip:** Apply a procedural world-space Z-up snow layer/shader blend (or Poly Haven CC0 `snow_02` / `snow_field_aerial` textures listed in `SKETCHFAB_REFERENCES.md`) onto `mountainside_1k.gltf` and hangar/container roofs for full blizzard accumulation matching the reference image.

---
