# AFV8s Variants

Six AFV8-based AI ground vehicles for Nuclear Option, delivered as one Blueprinter content entry.

| Vehicle | Role |
|---|---|
| AFV8 MLRADS | Long-range NL-98 air defense with IRM-S1 self-defense |
| AFV8 SPG 127 | Native-aimed 127 mm artillery with stop-to-fire behavior |
| AFV8 GLCM-225 | Cruise missile carrier with low-altitude flight and terminal climb/dive |
| AFV8 MRLS | 120 IGR-18 rockets in 60 cells, two sequential rounds |
| AFV8 GMC | Native Type 12 130 mm gun carrier |
| AFV8 MLRS(LR) | 24 full-size native artillery rockets in 24 cells |

## AI assistance disclosure

This mod was developed with substantial assistance from generative AI tools, including code, model and texture adaptation, integration, and test tooling. The project combines AI-assisted work with reused native game assets. AI assistance does not imply official endorsement by the game developers.

## Download and installation

Download **AFV8-0.1.3-NOMM.zip** from [Releases](https://github.com/jptecr2314/AFV8/releases/tag/v0.1.3).

Requires Nuclear Option **0.34.6**, BepInEx and Blueprinter **2.1.2**. Dependencies are not bundled.

1. Close the game.
2. Disable standalone copies of the included variants to avoid duplicate plugins/content.
3. **Upgrading from 0.1.2:** replace the previous `BepInEx/plugins/AFV8` folder with the new one. Do not merge over the old folder: its separate content bundles must not remain active alongside the unified bundle. Preserve any backups outside the active plugins directory.
4. Import the ZIP into NOMM and enable the package, or place its `BepInEx/plugins/AFV8` folder into a clean destination manually.

Place these vehicles in the mission editor as AI ground units. Base-selector availability depends on the mission, faction and compatible facilities. AGMC is not included in this package.

## Version 0.1.3

- Adds AFV8 MLRS(LR), with 24 native-size artillery rockets and native ballistic elevation for range.
- Unifies the six variants under the **AFV8s Variants** Blueprinter loading entry.
- Closes the turret-base gaps on MLRADS, GLCM, MRLS and the LR adaptation while retaining rotation clearance.
- MRLS and MLRS(LR) use native braking and fire only after settling. A move command during hatch opening cancels the pending shot without consuming ammunition; physical movement is rechecked before projectile creation.
- Preserves the MRLS 120-rocket sequence, LR 24-cell capacity, self-defense and GLCM low-altitude/terminal behavior.

## Validation and limits

The released runtime DLLs and content bundle are byte-identical to the installed local 0.1.21 build. Only the public package metadata and this README differ.

Primary-game single-player checks included a complete 24-cell LR salvo with clean physical exits, rearm and damage, plus sampled impacts at 12, 20 and 35 km. Stationary-launch checks recorded seven MRLS and four LR launches after braking, opening cancellation without ammo loss, and subsequent movement. Targets were protected and cues supplied to sustain the controlled tests; ambient firing was suppressed only by the private observer, which is not distributed. These samples do not certify every range, terrain, mission or multiplayer configuration, and are not an FPS benchmark.

The five-vehicle 0.1.2 release remains available in release history. This repository distributes package metadata; `components.json` records component versions and checksums and `meta.json` provides NOMM metadata.
