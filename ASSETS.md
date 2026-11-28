# Asset sources & licenses

| Asset | Source | License |
|---|---|---|
| Buildings, roads props, streetlights, cars, bushes, watertower (citybits) | KayKit City Builder Bits 1.0 - github.com/KayKit-Game-Assets/KayKit-City-Builder-Bits-1.0 | CC0 |
| Character (Rogue, animated) | KayKit Character Pack Adventurers 1.0 - github.com/KayKit-Game-Assets/KayKit-Character-Pack-Adventures-1.0 | CC0 |
| Sky HDRI wasteland_clouds_puresky (1K) | Poly Haven - polyhaven.com/hdris/wasteland-clouds-puresky | CC0 |
| Asphalt, sand, brick pavement, plaster textures (1K) | Poly Haven - polyhaven.com (asphalt_02, coast_sand_02, brick_pavement_02, plastered_wall_04) | CC0 |
| Nile water, palm trees, minaret, street layout, all code | Self-made in Godot 4.7.2 | - |

# Rendering settings
- Web: Compatibility renderer (gl_compatibility, WebGL2). APK: Mobile renderer (Vulkan).
- ACES tonemap, saturation 1.1, contrast 1.03, NO color filter/overlay.
- Directional sun with soft shadows (shadow_blur 1.2), sky ambient 0.75, light distance fog.
- Water: custom shader, vertex waves + analytic normals, shallow->deep color gradient, fresnel sky tint.

# Tested vs not tested
- Tested: Web build running in Chrome 157 headless with SwiftShader SOFTWARE rendering: ~7 FPS (software floor, not representative of real hardware). Scene, character movement (WASD), animations, camera views 1-5 all verified by screenshots.
- NOT tested: real phone (no device/emulator here). APK is signed (debug) and verified structurally, not run on hardware.
