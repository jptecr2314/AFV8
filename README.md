# AFV8s Variants

Seven AFV8-based AI ground vehicles for Nuclear Option in one Blueprinter loading entry.

| Vehicle | Role |
|---|---|
| AFV8 MLRADS | NL-98 air defense with IRM-S1 self-defense |
| AFV8 SPG 127 | 127 mm gun, native ballistics and stop-to-fire |
| AFV8 GLCM-225 | Cruise missiles with low flight and terminal climb/dive |
| AFV8 MLRS | 120 rockets, sequential launch |
| AFV8 MLRS(LR) | 24 artillery rockets |
| AFV8 GMC 130 | Native Type 12 130 mm gun |
| AFV8-30 Terminator | Twin 30 mm guns and four AT-145 missiles |

## AI assistance and native assets

This mod was developed with substantial AI assistance in code, modeling, textures, integration and testing. It reuses/adapts native Nuclear Option resources. It is a community mod, not an official game release.

## Installation

Download AFV8-0.1.4-NOMM.zip from the release. Requires Nuclear Option 0.34.6, BepInEx and Blueprinter 2.1.2, supplied separately.

Close the game. Replace the previous BepInEx/plugins/AFV8 folder before importing with NOMM; do not overlay old bundles. Keep backups outside active plugins. Disable standalone copies of included variants, including Dual30/Terminator. Place vehicles as AI ground units in the mission editor. Base selection depends on mission/faction/facilities. AGMC is not included.

## Version 0.1.4

- Adds AFV8-30 Terminator as a seventh separate variant, preserving GMC 130.
- Preserves a single AFV8s Variants content entry.
- GLCM: native spacing, maritime height reference 8 m, land reference 20 m; terminal pop-up retained. These are control references, not guaranteed exact clearance.
- MLRS/LR reject ships and aircraft and require clear conservative line of sight plus a clear initial tube exit. Stationary firing and 120/24-round sequences retained.
- Corrects LR rear camouflage UV/tangents without extra triangles.
- Updates SPG muzzle-origin aiming and native ballistic feedback without changing ammunition damage or speed.
- Uses bounded native obstacle updates for moving owned vehicles; avoids a Mono crash caused by detouring job-related routines.

## Validation and limitations

Runtime DLLs and content are byte-identical to the tested local 0.1.23 candidate. Only public metadata and this README differ. Seven unique definitions registered together. Private native single-player testing with full GMC/SPG enabled covered Terminator AI movement, 18 turret poses, native gun emission calls, four AT-145 launches, recoil, turret damage/fire inhibition and hull destruction/wreck. Private observers are not included.

SPG primary-game tests: stationary targets at 600/1200 m had 8/8 damage contacts. At 2400 m, four targets were neutralized with attributed damage, but 18 shots produced only seven selected-target contacts and six damage-bearing shots: residual misses remain. Moving-target accuracy is not validated. An earlier frozen run was rejected; the repeat completed. This is not a universal precision, FPS, terrain, hangar, KAR or multiplayer certification.

Prior releases remain available. components.json lists versions and hashes.
