# Assets Provenance & License Manifest — 《向阳》(XiangYang / Sunroom)

All 3D models, PBR texture maps, sky panoramas, procedural architectural geometry, and launcher artwork in this repository are **100% original project assets** created specifically for this project and released under the repository's **MIT License** ([LICENSE](./LICENSE)). Zero third-party copyrighted models, textures, fonts, or stock packs are included.

---

## 1. Hero 3D Furniture & Windowsill Meshes (`Assets/XiangYang/Models/` & `Assets/XiangYang/Textures/Hero/`)

Generated via **PICO AI Generation Service** from original concept references, post-processed into origin-symmetric (`min == -max`) Unity `.obj` meshes and resolution-tiered `512×512` URP/glTF PBR map sets (`BaseMap`, OpenGL tangent-space `Normal`, dual-protocol `R/A + G/B` `MetallicSmoothness`, and cavity-enhanced `AO`):

| Asset | Mesh Path | Vertices | Triangles | PBR Maps (`512×512` PNG) | License |
| --- | --- | ---: | ---: | --- | --- |
| 3-Seater Oatmeal Linen Sofa | `Assets/XiangYang/Models/Hero_Sofa.obj` | 10,371 | 16,112 | `Hero_Sofa_{BaseMap,Normal,MetallicSmoothness,AO}.png` | Original / MIT |
| White Oak Coffee Table w/ Teapot & Book | `Assets/XiangYang/Models/Hero_CoffeeTable.obj` | 8,803 | 12,932 | `Hero_CoffeeTable_{BaseMap,Normal,MetallicSmoothness,AO}.png` | Original / MIT |
| Japandi White-Oak & Bouclé Armchair | `Assets/XiangYang/Models/Hero_Armchair.obj` | 8,542 | 11,324 | `Hero_Armchair_{BaseMap,Normal,MetallicSmoothness,AO}.png` | Original / MIT |
| Brushed-Brass & Pleated Dome Floor Lamp | `Assets/XiangYang/Models/Hero_FloorLamp.obj` | 6,441 | 9,540 | `Hero_FloorLamp_{BaseMap,Normal,MetallicSmoothness,AO}.png` | Original / MIT |
| Fiddle-Leaf Fig in Ribbed Ceramic Pot | `Assets/XiangYang/Models/Hero_Plant.obj` | 13,833 | 20,148 | `Hero_Plant_{BaseMap,Normal,MetallicSmoothness,AO}.png` | Original / MIT |
| Sunlit Sleeping Ginger Cat (Windowsill) | `Assets/XiangYang/Models/Hero_SunCat.obj` | 7,184 | 11,208 | `Hero_SunCat_{BaseMap,Normal,MetallicSmoothness,AO}.png` | Original / MIT |
| Brushed-Brass Equatorial Armillary Sundial | `Assets/XiangYang/Models/Hero_Sundial.obj` | 8,048 | 11,850 | `Hero_Sundial_{BaseMap,Normal,MetallicSmoothness,AO}.png` | Original / MIT |
| Scandinavian White-Oak & Bronze Work Desk w/ Laptop, Mug & Brass Lamp (v4.0.0) | `Assets/XiangYang/Models/Hero_WorkDesk.obj` | 11,311 | 16,360 | `Hero_WorkDesk_{BaseMap,Normal,MetallicSmoothness,AO}.png` | Original / MIT |
| Wabi-Sabi Ceramic & Brass Vessels on Travertine Tray (v4.0.0) | `Assets/XiangYang/Models/Hero_LedgeVessels.obj` | 11,920 | 19,758 | `Hero_LedgeVessels_{BaseMap,Normal,MetallicSmoothness,AO}.png` | Original / MIT |
| **Total Hero 3D Budget** | **9 Hero Models** | **86,453** | **129,232** | **36 PBR Texture Maps** | **Original / MIT** |

---

## 2. Architectural & Sky Textures (`Assets/XiangYang/Textures/Arch/`)

Created from **7 original AI-generated architectural/sky images** and processed into seamless PBR maps (Sobel tangent-space normal maps, wood/wool/glass smoothness maps, window-calibrated sky panoramas, and analytical lighting masks):

| Texture Family | Files | Resolution | Source & Derived Maps | License |
| --- | --- | --- | --- | --- |
| Scandinavian White Oak Floor | `Arch_FloorOak_{BaseMap,Normal,MetallicSmoothness}.png` | `512×512` | Original oak plank image (2×2 longitudinal wide-plank tiling) + derived plank-bevel normal & satin oil smoothness | Original / MIT |
| Woven Wool Bouclé Rug | `Arch_RugBoucle_{BaseMap,Normal,MetallicSmoothness}.png` | `512×512` | Original full-bleed bouclé rug image + derived wool-loop micro-relief normal & matte roughness | Original / MIT |
| Venetian Limewash Plaster Wall | `Arch_WallPlaster_{BaseMap,Normal}.png` | `256×256` | Original seamless limewash plaster image + derived stucco trowel normal (shared across `MatWallSunlit`, `MatWallSunset`, `MatWallShade`) | Original / MIT |
| Wabi-Sabi Relief Gallery Painting | `Arch_WallArt_{BaseMap,Normal}.png` | `512×512` | Original edge-to-edge plaster arch canvas + derived sculptural relief normal | Original / MIT |
| Modern Residential High-Rise Facade | `Arch_OppFacade_{BaseMap,Normal,MetallicSmoothness}.png` | `512×512` | Original high-rise elevation (2×2 tiled) + derived balcony recess normal & glass/stone reflectance mask | Original / MIT |
| 4-Time Sky Panoramas | `Arch_Sky{Noon,Sunset,Dawn,Dusk}.png` | `768×432` | 2 original clear-day cirrus & golden-hour sunset sky panoramas + window-band composition & dawn/dusk color grading | Original / MIT |
| Soft Sunlight, Tyndall Beam & Contact AO | `SunPatchSoft.png`, `SunBeamFade.png`, `ContactShadowSoft.png` | `256×256` | Pure analytical Python-generated alpha feathering & grounding shadow masks | Original / MIT |

---

## 3. Procedural Architectural Meshes & Icons (`Assets/XiangYang/Generated/`)

Generated deterministically in C# (`Assets/Editor/XiangYangProceduralAssets.cs`):

- **Procedural Meshes (`Assets/XiangYang/Generated/Meshes/`)**: `ChamferedBox.asset`, `ChamferedCylinder.asset`, `SmoothSphere.asset`, `ArcCapsule.asset`, `LampShadeCone.asset`, `SunQuadXZ.asset`, `SunBeamRibbon.asset`, `SheerCurtainDrape.asset` — all origin-centered and Z-symmetric (`Asymmetric Z AABB meshes = 0`).
- **Procedural Textures (`Assets/XiangYang/Generated/`)**: `Textures/HudBevelAO.png` (`128×128`), `AppIcon_1024.png` (`1024×1024` launcher icon).
- **Shared Materials (`Assets/XiangYang/Generated/Materials/`)**: `36/36` standard Unity URP (`Lit` / `Unlit`) `.mat` assets, `0` custom HLSL / ShaderGraph files.
