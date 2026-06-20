# Mercer Spheres Craft

A Satisfactory mod (1.2 / SML 3.12). Produce **Mercer Spheres** in your factory from SAM Fluctuators — by hand or fully automated — instead of hunting them across the map.

## What it adds

- A recipe: **SAM Fluctuator → Mercer Sphere**.
- Craftable **both ways**:
  - **By hand** at the Craft Bench.
  - **Automated** in the Constructor.

## How to unlock

- Research **"Mercer Spheres Craft"** in the MAM (Molecular Analysis Machine), in its own category.
- Costs SAM Fluctuators to research. Once done, the recipe is available at the Craft Bench and the Constructor.

## How it works (technical)

Content-only mod (no C++):
- `Recipe_MercerSphere` — `Desc_SAMFluctuator` → `Desc_WAT2` (Mercer Sphere), produced in `BP_WorkBenchComponent` (manual) and `Build_ConstructorMk1` (auto).
- `Schematic_MercerCrafting` (type `EST_MAM`) unlocks the recipe; cost in SAM Fluctuators.
- `ResearchTree_MercerCrafting` — a one-node MAM research tree referencing the schematic.
- `RootGameWorld_NidereTools_MercerCrafting` (Root GameWorldModule) registers the research tree.
- All schematic/tree assets set `Include in Builds = PublicBuilds`.

## Building

Place this plugin in `<StarterProject>/Mods/GameFeatures/`, then package with Alpakit (SML 3.12 / UE 5.6.1-CSS toolchain).

## License

All rights reserved unless noted otherwise.
