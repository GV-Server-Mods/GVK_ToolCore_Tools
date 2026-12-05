---
title: Ship welders, grinders and drills
covers:
  - Content/Data/CubeBlocks_GVK_Tools.sbc
  - Content/Data/ModAdjuster/CubeBlocks_VanillaTools_ModAdjuster.xml
  - Content/Data/ToolCoreFiles.txt
---

# Ship welders, grinders and drills

Why the `GVK_*` ship tools exist beside the vanilla ones, and why their ToolCore numbers are what they are. The numbers themselves live in `CubeBlocks_GVK_Tools.sbc`; this page keeps the reasons, so a later change doesn't undo a choice by accident. Written from the 2026-08-25 to 2026-08-28 design sessions, checked against the SBC on 2026-12-05.

## 1. Why new subtypes beside the vanilla tools (the blueprint rule)

ToolCore wants its tools to be `ConveyorSorter` blocks. The block's identity in a save or blueprint is the exact pair (TypeId, SubtypeId), for example `MyObjectBuilder_ShipWelder` + `LargeShipWelder`. Keen does no fuzzy matching. If an SBC turned the vanilla welder into a `ConveyorSorter` with the same subtype, every grid and blueprint that holds the old pair loads with that block missing (the log says `Definition ... was not found. Removing block.`), and projections drop it.

So the mod keeps the vanilla definitions alive and adds new ones:

- The vanilla welders, grinders and drills (and their Heavy Industry reskins) are hidden by ModAdjuster (`Public` false, `GuiVisible` false). Old grids and blueprints keep loading and projecting; players build the new tool when they next replace one.
- The new tools use their own subtypes (`GVK_LargeShipWelder` and so on), type `ConveyorSorter`, the vanilla models and the GVK recipes and reach.
- ModAdjuster keeps GVK's anti-Clang values (`DeformationRatio` 0.2, `UsesDeformation` false) on the hidden vanilla blocks, so a leftover vanilla tool is no weaker against crash damage.

Rejected: overriding the vanilla subtypes as `ConveyorSorter` (breaks every saved blueprint, and the save must be rewritten by hand with the server off); a script that swaps a vanilla tool the moment it is built (more code to run on every block add, and the old blocks stay in old grids anyway).

## 2. What each ToolCore knob buys

| Knob | What it does | GVK use |
| --- | --- | --- |
| `UpdateInterval` | Ticks between passes. Also paces how fast a turret refreshes its target list. | Welders and grinders 20 (3 passes a second). Drills 60, which keeps voxel queries off the physics thread. |
| `Speed` | Work done per pass. This is the balance knob. | Welders and grinders 2, so 3 passes x 2 = 6 units a second, the same progress as the vanilla tool with half the passes. |
| `WorkRate` | Blocks worked in the same pass. | Welders 4, grinders 2 (so a small-grid grinder is not stuck on one block at a time). The salvage turret 1. |
| `CacheBlocks` | Keeps the target blocks in memory instead of searching the spatial tree each pass. | On for every welder, grinder and the turret. |
| `DamageCharacters` | Whether the tool also raycasts people. | Off for welders and the turret, which skips the character hitbox query on every pass. Check the SBC for the grinders and drills. |

**To make a tool weaker, lower `Speed`. Don't raise `UpdateInterval`.** A long interval makes the tool feel laggy (up to a second before it notices a block), skips blocks a moving beam sweeps across between passes, and slows a turret's retargeting. `UpdateInterval` is a server-load setting, not a balance one.

## 3. Salvage Beam Turret settings that look odd

- It runs on the `Utility` resource sink group (the owner's choice 2026-08-28, after it seemed to work unpowered); the ship welders, grinders and drills use `Defense`.
- `IdlePower` must stay above 0. ToolCore treats a block whose required power is 0 as powered, even on a dead grid, so a 0 idle draw lets the turret run with no power.
- The weld beam is the cyan one and the grind beam orange-red, with the emitter particles removed and only the centre beam and the hit effect left (2026-08-28).
- Speed on non-friendly grids is a per-mode multiplier (`NonFriendlyMult`, added when ToolCore gained ownership-relation speeds, 2026-08-25). The owner asked for 50% on enemy blocks; the SBC now has 1 in weld mode and 0.25 in grind mode, so grinding an enemy wreck is slower than welding. Check the SBC before quoting a figure.
- The beam is a line, not a sphere, for the reasons in [salvage-beam-turret.md](salvage-beam-turret.md).

## 4. Settled balance

- Reach is about double the vanilla tools': welders 4.0 m large and 2.3 m small, grinders 2.8 m and 2.6 m, drill cutouts 2.1 m large, 1.5 m small and a wider Advanced Ship Drill (the SBC has the current radius).
- The Advanced Ship Drill is the 3-UP drill class and needs Prototech machinery.
- The old plan to disable the small-grid welder (radius 0.1, a rule from GVK_Settings) was not carried into the new tools; the small welder works at 2.3 m.
- All the tool tweaks that used to sit in GVK_Settings now live here; GVK_Settings keeps only the ore detector ranges.
