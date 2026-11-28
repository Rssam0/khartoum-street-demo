# Asset Register - Khartoum Nile Street demo

| Asset | Source | Link | License | Commercial use | Attribution needed | Modified |
|---|---|---|---|---|---|---|
| Sky HDRI wasteland_clouds_puresky (1K) | Poly Haven | https://polyhaven.com/a/wasteland_clouds_puresky | CC0 1.0 | Yes | No | No |
| palm_tree.glb (428 tris, bark + 15 alpha fronds) | Realistic-assets agent (self-made) | delivered via Instinct | CC0 1.0 | Yes | No | No (frond material set to alpha-scissor 0.4 in engine) |
| lamp_curved_double.glb (348 tris, curved double-arm, emissive heads) | Realistic-assets agent (self-made) | delivered via Instinct | CC0 1.0 | Yes | No | No |
| Road007 (asphalt with baked lane markings, 1K) | ambientCG | https://ambientcg.com/view?id=Road007 | CC0 1.0 | Yes | No | No |
| concrete_pavement (sidewalk slabs, 1K) | Poly Haven | https://polyhaven.com/a/concrete_pavement | CC0 1.0 | Yes | No | No |
| Facade plasters: yellow_plaster_02, white_plaster_02, beige_wall_001, clay_plaster (1K) | Poly Haven | https://polyhaven.com/a/<name> | CC0 1.0 | Yes | No | Tinted per building |
| Facade plasters: PaintedPlaster015/016/017, Plaster007 (1K) | ambientCG | https://ambientcg.com/view?id=<ID> | CC0 1.0 | Yes | No | Tinted per building |
| coast_sand_02 (ground/sand, 1K) | Poly Haven | https://polyhaven.com/a/coast_sand_02 | CC0 1.0 | Yes | No | No |
| asphalt_02, brick_pavement_02, plastered_wall_04 (1K, legacy areas) | Poly Haven | https://polyhaven.com/a/<name> | CC0 1.0 | Yes | No | No |
| Character (Rogue, animated) | KayKit Character Pack Adventurers 1.0 | https://github.com/KayKit-Game-Assets/KayKit-Character-Pack-Adventures-1.0 | CC0 1.0 | Yes | No | No |
| Parked cars, bushes, watertower, leafy trees (temporary) | KayKit City Builder Bits 1.0 | https://github.com/KayKit-Game-Assets/KayKit-City-Builder-Bits-1.0 | CC0 1.0 | Yes | No | Tinted |
| Nile water shader, buildings generator, minaret, curbs, bridge, boats, wall/railing, drain covers, all code | Self-made in Godot 4.7.2 | this repo | - | - | - | - |

# Rendering settings
- Web: Compatibility renderer (gl_compatibility, WebGL2). APK: Mobile renderer (Vulkan).
- ACES tonemap, saturation 1.1, contrast 1.03, NO color filter/overlay.
- Sky: wasteland_clouds_puresky HDRI (energy 0.55), ambient 0.52, warm sun (1.0, 0.96, 0.88) at 1.25 energy, soft shadows (blur 1.2), light distance fog 0.0008.
- Water: custom shader, vertex waves + analytic normals, shallow->deep gradient, mild fresnel sky tint.
- Controls: dynamic left-half joystick (dead zone 0.18, analog speed), right-half camera drag (yaw+pitch), JUMP button, landscape orientation, WASD+Space on desktop.

# Tested vs not tested
- Tested: Web build in headless Chrome with SwiftShader SOFTWARE rendering (~7 FPS floor, not representative). Touch controls verified with simulated touch events (joystick, camera drag, jump). Scene views verified by screenshots.
- NOT tested: real phone (no device/emulator here). APK is debug-signed and structurally valid, not run on hardware.
