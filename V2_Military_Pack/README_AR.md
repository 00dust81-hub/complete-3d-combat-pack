# حزمة المركبات والمعدات العسكرية والقاعدة القطبية (Military Pack V2)

تم تجميع هذه الحزمة من **مكتبات مجانية مفتوحة ومرخّصة قانونياً** (`CC0 1.0` / `CC BY 4.0` / `CC BY 3.0` / `BSD-3-Clause` / `US Gov Public Domain`)، وتم التحقق من سلامة كل ملف ثلاثي الأبعاد وفحص **80 صورة معاينة** بصرياً.

- **إجمالي المحتوى:** **77 مجسماً ثلاثي الأبعاد** (`64` ملف `.glb` + `13` طقم `.gltf` بخامات PBR خارجية) + **3 ملفات إضاءة محيطية `.hdr`** للبيئة الثلجية = **80 أصلاً** مع **80 صورة معاينة**.
- **الحجم الخام:** نحو **177 MB** قبل الضغط.
- **الاستخدام:** جاهزة لـ **Blender 4.x+** / **Unreal Engine 5** / **Unity (glTFast)** / **Godot 4.x+** / **Three.js**.

> افتح ملف [`06_Viewer/index.html`](06_Viewer/index.html) في أي متصفح (دون الحاجة للإنترنت) لتصفّح جميع المعاينات والبحث والتصفية حسب القسم أو الترخيص أو الصيغة!

---

## محتويات الحزمة حسب المجلد

### 1. `01_Land_Vehicles/` — المركبات البرية والمدرعات (27 مجسم `.glb` — 44.21 MB)
- **مجسمات Mint.gg (CC0 1.0 — 17 مجسماً قياسياً غير مضغوط بدون ملحقات مطلوبة):**
  - **مدرعات ودفع رباعي تكتيكي / MRAP:**
    - `01_armored_mrap_4x4_tan_turret.glb` (برج رشاش صحراوي)
    - `02_armored_tactical_suv_black.glb` (SUV مدرّع أسود)
    - `03_swat_armored_mrap_4x4_black.glb` (مدرّعة SWAT سوداء)
    - `04_tactical_camo_4x4_suv.glb` (دفع رباعي مموّه)
    - `05_armored_mrap_4x4_desert_rws.glb` (مدرّعة صحراوية بمنصة سلاح)
    - `06_armored_security_6x6_grey.glb` (مدرّعة 6×6 رمادية)
  - **دبابات وخيال علمي وناقلات:**
    - `07_scifi_hover_battle_tank.glb` (دبابة خيال علمي طافية)
    - `08_scifi_spider_tank_mech.glb` (روبوت دبابة عنكبوتية رباعي الأرجل)
    - `09_tracked_battle_tank_olive.glb` (دبابة مجنزرة زيتية)
    - `10_wheeled_8x8_apc_turret.glb` (ناقلة جنود 8×8 ببرج مدفع)
  - **عربات استطلاع وبقي (Buggies / ATV):**
    - `11_dune_buggy_rollcage.glb` (بقي صحراوي بقفص حماية)
    - `12_rock_crawler_tube_buggy.glb` (عربة تسلق أنبوبية)
    - `13_military_open_4x4_jeep.glb` (جيب عسكري مفتوح 4×4)
    - `14_military_utility_atv.glb` (دبابة/رباعية ATV عسكرية)
  - **شاحنات عسكرية ثقيلة:**
    - `15_military_6x6_truck_rugged.glb` (شاحنة 6×6 عسكرية)
    - `16_military_6x6_truck_cabover.glb` (شاحنة 6×6 بمقصورة أمامية)
    - `17_expedition_4x4_heavy_truck.glb` (شاحنة قيادة ومهام 4×4 صحراوية)
- **مجسمات واقعية عالية التفاصيل (CC BY 4.0 عبر `exusiaiwei/ba-sandbox` — 10 مجسمات):**
  - `18_m1a1_abrams_mbt.glb` (دبابة M1A1 Abrams — 49.3k مثلث)
  - `19_t90am_mbt.glb` (دبابة T-90AM — 19.4k مثلث)
  - `20_m2_bradley_ifv.glb` (مدرّعة M2 Bradley IFV)
  - `21_bmp2_ifv.glb` (مدرّعة BMP-2 IFV)
  - `22_m1126_stryker_8x8_icv.glb` (ناقلة M1126 Stryker 8×8 برشاش M2 عيار .50 وأكياس رمل)
  - `23_btr80_8x8_apc.glb` (ناقلة BTR-80 8×8)
  - `24_hmmwv_m998a1_humvee.glb` (هامر HMMWV M998A1 صحراوية)
  - `25_gaz2330_tigr_4x4.glb` (مدرّعة GAZ-2330 Tigr برشاش سقف وأنبوب تنفس — 58.1k مثلث)
  - `26_m978_hemtt_8x8_truck.glb` (شاحنة M978 HEMTT 8×8)
  - `27_ural_4320_6x6_truck.glb` (شاحنة Ural 4320 6×6)

> **ملاحظة تقنية للمجسمات `18–27`:** تستخدم ضغط `EXT_meshopt_compression` وخامات `EXT_texture_webp` مع `KHR_mesh_quantization` (تعمل مباشرة في Blender 4.x+ وGodot 4 وUE5 وUnity glTFast وThree.js مع `MeshoptDecoder`).

---

### 2. `02_Air_Sea_Vehicles/` — المركبات الجوية والبحرية والمسيّرات (13 مجسم `.glb` — 24.34 MB)
- **المروحيات وطائرات الإسناد الجوي:**
  - `AH64D_Apache_CCBY4.glb` (مروحية AH-64D Apache مع رادار Longbow وصواريخ Hellfire)
  - `Mil_Mi35M_CCBY4.glb` (مروحية Mil Mi-35M داكنة هجومية)
  - `UH60_BlackHawk_CCBY4.glb` (مروحية UH-60 Black Hawk — 85.6k مثلث)
  - `F16D_Block60_CCBY4.glb` (مقاتلة F-16D Block 60 مسلّحة)
  - `Su25_Frogfoot_CCBY4.glb` (طائرة هجوم أرضي Su-25 مموّهة)
- **السفن الحربية والزوارق البحرية والبرمائية:**
  - `USS_ArleighBurke_DDG51_CCBY4.glb` (مدمرة DDG-51 Arleigh Burke كاملة — 49.4k مثلث)
  - `Amphibious_Landing_Craft_CC0.glb` (قارب إنزال برمائي LCU)
  - `Patrol_Cutter_CC0.glb` (سفينة دورية بحرية ببرج أمامي ومهبط مروحيات)
- **طائرات الدرون والمسيّرات القتالية:**
  - `FPV_Quadcopter_Drone_CC0.glb` (درون FPV رباعي المراوح بألياف كربونية وبطارية — بدون قذيفة معلّقة)
  - `Cinewhoop_FPV_Drone_CC0.glb` (درون FPV أسود/برتقالي محاط بحلقات حماية)
  - `MQ9_Reaper_GameReady_CCBY4.glb` (مسيرة هجومية MQ-9 Reaper)
  - `Shahed136_CombatUAV_CCBY4.glb` (مسيرة انتحارية مثلثية الجناح Shahed-136)
  - `S9_Mini_Drone_CCBY4.glb` (درون استطلاع صغير — يستخدم `KHR_draco_mesh_compression`)

---

### 3. `03_Ordnance_And_C4/` — الذخائر والقذائف والصواريخ والمتفجرات (9 مجسمات — 30.15 MB)
- **مسح ثلاثي الأبعاد حقيقي لذخائر وقنابل (`artillery_and_mortars/`, BSD-3-Clause — DFKI UXO Dataset 2024):**
  - `artillery_shell_scan.glb` (قذيفة مدفعية حقيقية — *ملاحظة: مائلة في المسح الأصلي، قم بتدويرها عمودياً داخل المحرك*)
  - `mortar_shell_scan.glb` (قذيفة هاون بزعانف خلفية)
  - `aerial_bomb_100lb_scan.glb` (قنبلة جوية 100 رطل)
  - `incendiary_bomb_scan.glb` (قنبلة حارقة متأكسدة)
- **صواريخ جو-جو موجّهة (`missiles/`, CC BY 4.0):**
  - `aim120_amraam.glb` (صاروخ AIM-120 AMRAAM)
  - `r77_aa_missile.glb` (صاروخ R-77 بزعانف شبكية)
- **أصول PBR عالية الدقة 2K (`ordnance_props/`, Poly Haven CC0 1.0, `.gltf` + `.bin` + textures):**
  - `ammo_box_polyhaven/ammo_box_2k.gltf` (صندوق ذخيرة 7.62mm صدئ)
  - `stick_grenade_polyhaven/stick_grenade_2k.gltf` (قنبلة يدوية بعصا خشبية)
- **متفجرات C4 (`c4_explosives/`, CC BY 3.0):**
  - `c4_jtoastie_ccby3.glb` (عبوة C4 بأسلوب *stylized* B- مع لوحة أرقام وشاشة وزر تفجير — خامات ألوان PBR مسطحة بدون صور)

> **ملاحظة عدم التكرار:** عناصر مثل `demolition-charge` و`directional-mine` و`field-mortar` و`frag-grenade` و`flashbang` و`smoke-grenade` موجودة بالفعل في حزمة V1 (`02_Realistic_Weapons_Grenades_GLB/` أو `01_Weapons_Realistic_GLB/`).

---

### 4. `04_Arctic_Base_Map/` — القاعدة العسكرية القطبية والبيئة الثلجية (28 مجسماً + 3 HDRIs — 78.37 MB)
- **مباني وهياكل القاعدة (`models/`, 17 ملف `.glb`):**
  - `aircraft_hangar.glb` (حظيرة طائرات مقوّسة بأبواب مفتوحة)
  - `quonset_hut_garage.glb` (كراج Quonset فولاذي)
  - `concrete_bunker.glb` (مخبأ/دشمة خرسانية مسلحة)
  - `army_base_compound.glb` (مجمع قاعدة عسكرية مع برج مراقبة)
  - `military_checkpoint.glb` (نقطة تفتيش وحراسة)
  - `military_barracks.glb` (ثكنة عسكرية)
  - `airport_control_tower.glb` (برج مراقبة وتحكم برادار)
  - `arctic_office_container.glb` (حاوية مكتب قطبية بيضاء مع درج)
  - `crawler_crane.glb` (رافعة برجية مجنزرة)
  - `weather_station.glb` (محطة أرصاد جوية قطبية)
  - `shipping_container_40ft_red.glb`، `shipping_container_blue.glb`، `shipping_container_open_green.glb` (حاويات شحن صناعية)
  - `portable_light_tower.glb` (برج كشافات إضاءة متنقل)
  - `nasa_radome.glb` (قبة رادار NASA بيضاء — *ملاحظة: هندسة جيوديسية بدون خامات صورية*)
  - `nasa_70m_dish.glb` (طبق رادار فولاذي 70م من NASA)
  - `sandbag_barricade.glb` (ساتر أكياس رمل — CC BY 4.0 من Sint 3D)
- **أطقم Poly Haven PBR 1K (`polyhaven/`, 11 طقم `.gltf` + `.bin` + `textures/`، CC0 1.0):**
  - `modular_chainlink_fence` (سياج شبكي أمني معياري)
  - `concrete_road_barrier` (حاجز خرساني للطرق)
  - `portable_searchlight` (كشاف عسكري)
  - `Barrel_01`، `barrel_03` (براميل وقود معدنية)
  - `old_military_crate`، `wooden_military_crate` (صناديق عسكرية)
  - `ammo_box` (صندوق ذخيرة 1K)
  - `portable_generator` (مولد كهربائي ميداني)
  - `metal_jerrycan_green` (جالون وقود معدني)
  - `mountainside` (جرف صخري — *ملاحظة: صخر عارٍ بدون ثلج؛ أضف shader ثلج علوي أو خامة `snow_02` من Poly Haven المذكورة في `SKETCHFAB_REFERENCES.md`*)
- **إضاءة السماء والبيئة الثلجية (`hdri/`, 3 ملفات `.hdr`، CC0 1.0):**
  - `winter_lake_01_1k.hdr` (غسق أزرق/برتقالي فوق بحيرة متجمدة)
  - `snow_field_2_1k.hdr` (سماء ثلجية غائمة عاصفة)
  - `pylons_1k.hdr` (هيكل خرساني مهجور مغطى بالثلج)

---

## ملاحظات صريحة حول النواقص والقيود

بعض التصميمات الدقيقة في الصور المرجعية غير متوفرة كتنزيل مباشر مفتوح بدون حساب Sketchfab مجاني. جمعنا **روابط Sketchfab المجانية الموثقة** لكل منها في [`SKETCHFAB_REFERENCES.md`](SKETCHFAB_REFERENCES.md):
- دبابة خيال علمي مجنزرة بتوهج برتقالي (البدائل المضمنة: دبابة طافية `07_scifi_hover_battle_tank.glb` + M1A1 وT-90AM).
- بقي صحراوي برشاش سقف .50 (البدائل المضمنة: بقيات بدون رشاش + `25_gaz2330_tigr_4x4.glb`).
- شاحنة 6×6 بمنصة صواريخ HIMARS/MLRS (البدائل المضمنة: شاحنات Ural 4320 وM978 HEMTT).
- قارب هجومي برمائي مجنزَر بمدفع دبابة (البدائل المضمنة: مدمرة DDG-51 + قارب إنزال LCU + سفينة دورية).
- درون FPV مسلّح بقذيفة هاون معلّقة (يمكن تركيب `mortar_shell_scan.glb` أو `aim120_amraam.glb` أسفل `FPV_Quadcopter_Drone_CC0.glb` في Blender).
- عبوة C4 فوتوريالية بخامات PBR (المضمنة `c4_jtoastie_ccby3.glb` بأسلوب stylized؛ بدائل Sketchfab PBR 2K موثقة).
- `artillery_shell_scan.glb` مائلة، `nasa_radome.glb` بدون خامات صور، `mountainside_1k.gltf` صخر بدون ثلج.

---

## طريقة التشغيل والاستيراد في البرامج

### Blender (4.0 أو أحدث)
1. `File → Import → glTF 2.0 (.glb/.gltf)`
2. يدعم Blender 4+ تلقائياً إضافات `EXT_meshopt_compression` و`EXT_texture_webp` و`KHR_draco_mesh_compression` و`KHR_mesh_quantization`.
3. لملفات `.gltf` (Poly Haven): حافظ على مجلد `textures/` وملف `.bin` بجانب ملف `.gltf` دون نقلهم منفصلين.
4. لملفات `.hdr`: في **Shader Editor → World** أضف عقدة `Environment Texture` واربطها بـ `Background`.

### Unreal Engine 5 (5.3+)
1. اسحب ملفات `.glb` / `.gltf` مباشرة إلى **Content Browser** (فعّل إضافة `Interchange` / `glTF Importer` إن لزم الأمر).
2. لملفات `meshopt` أو `draco` إن لم يتعرف عليها المستورد الافتراضي، استخدم أداة **glTFPack** أو افتحها في Blender وأعد تصديرها كـ `FBX` أو `GLB` غير مضغوط.
3. لملفات `.hdr`: استوردها كـ `HDR` وضعها داخل `Skylight` أو `Sky Sphere`.

### Unity (2022.3 LTS / Unity 6)
1. ثبّت حزمة **`glTFast`** (`com.unity.cloud.gltfast`) من **Package Manager** لدعم `.glb` و`meshopt` و`webp` و`draco`.
2. اسحب مجلد النموذج كاملاً (بما في ذلك `.bin` و`textures/`) إلى `Assets/`.

### Godot 4 (4.2+)
1. انسخ ملفات `.glb` أو مجلدات `.gltf` مباشرة إلى مجلد مشروعك (`res://`).
2. يستورد Godot 4 الخامات والـ PBR و`webp` و`KHR_mesh_quantization` مباشرة. (إذا ظهر تنبيه بشأن `EXT_meshopt_compression` في نسخة أقدم، أعد تصدير الملف من Blender بدون ضغط Meshopt.)

---

## التراخيص والاعتمادات
يرجى مراجعة ملف [`LICENSES_AND_CREDITS.md`](LICENSES_AND_CREDITS.md) للاطلاع على المصدر الدقيق والترخيص واسم المؤلف لكل أصل من الأصول الـ 80.
