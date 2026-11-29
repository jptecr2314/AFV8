# AFV8

Five AFV8-based AI ground vehicles for Nuclear Option:

| Vehicle | Role |
|---|---|
| AFV8 MLRADS | Long-range NL-98 air defense with IRM-S1 self-defense |
| AFV8 SPG 127 | Native-aimed 127 mm artillery with stop-to-fire behavior |
| AFV8 GLCM-225 | Cruise missile carrier with low-altitude flight and terminal climb/dive |
| AFV8 MRLS | 120 rockets in 60 cells, preserving the sequential launch cycle |
| AFV8 GMC | Type 12 native 130 mm gun carrier |

## Download and installation

Download **AFV8-0.1.2-NOMM.zip** from [Releases](https://github.com/jptecr2314/AFV8/releases/tag/v0.1.2).

Requires Nuclear Option **0.34.6**, BepInEx and Blueprinter **2.1.2**. Dependencies are not bundled.

1. Close the game.
2. Disable standalone versions of these vehicles to avoid duplicate plugins/content.
3. Import the ZIP into NOMM and enable AFV8, or merge its `BepInEx` folder into the game directory.
4. For a manual update, replace the previous `BepInEx/plugins/AFV8` folder instead of keeping old copies alongside it.

Place the vehicles in the mission editor as AI ground units. Base-selector availability depends on the mission, faction and compatible facilities.

## Version 0.1.2

Includes the five-vehicle package and the GMC fire-safety optimization. Live turret bindings replace repeated hierarchy/reflection lookups, with cleanup on disable/destruction and rebinding on reactivation. Native obstacle checks, gun ballistics, ammunition, damage and artwork are preserved.

The primary-game single-player test used 12 GMCs, 12 native MBTs and 12 APC targets. All GMCs fired autonomously. The measured GMC safety callback fell from 0.033–0.037 to 0.014 ms/frame across the 12 vehicles in the ready phase. This is callback cost, not total vehicle cost or a promised FPS gain. External-obstacle, damaged-turret and binding-lifecycle checks passed.

An earlier zero-shot test did not reproduce when its original test binary and old GMC runtime were repeated. Its historical cause remains unproven. Remote multiplayer and every mission/map combination have not been certified.

This repository distributes the release package. `components.json` records the included runtime/content versions and checksums; `meta.json` provides NOMM package metadata.
