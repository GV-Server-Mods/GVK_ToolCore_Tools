---
title: Ship welders, grinders and drills
covers:
  - Content/Data/CubeBlocks_GVK_Tools.sbc
  - Content/Data/ModAdjuster/CubeBlocks_VanillaTools_ModAdjuster.xml
  - Content/Data/ToolCoreFiles.txt
checked: 2026-12-29
---

# Ship welders, grinders and drills

Why the `GVK_*` ship tools exist beside the vanilla ones, and why their ToolCore numbers are what they are. The numbers themselves live in `CubeBlocks_GVK_Tools.sbc`; this page keeps the reasons, so a later change doesn't undo a choice by accident. Written from the 2026-08-25 to 2026-08-28 design sessions.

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
| `Speed` | Work done per pass. This is the balance knob. | Welders and grinders 2, so 3 passes x 2 = 6 units a second on each block, what a vanilla tool does to a single block with twice the passes. Vanilla splits that between the blocks it works (down to a quarter each); ToolCore gives it in full to each of the `WorkRate` blocks. |
| `WorkRate` | Blocks worked in the same pass. | Welders 4, grinders 2 (so a small-grid grinder is not stuck on one block at a time). The salvage turret 1. |
| `CacheBlocks` | Keeps the target blocks in memory instead of searching the spatial tree each pass. | On for every welder, grinder and the turret. |
| `DamageCharacters` | Whether the tool also raycasts people. | Off for welders and the turret, which skips the character hitbox query on every pass. Check the SBC for the grinders and drills. |

**To make a tool weaker, lower `Speed`. Don't raise `UpdateInterval`.** A long interval makes the tool feel laggy (up to a second before it notices a block), skips blocks a moving beam sweeps across between passes, and slows a turret's retargeting. `UpdateInterval` is a server-load setting, not a balance one.

## 3. Salvage Beam Turret settings that look odd

- It runs on the `Utility` resource sink group (the owner's choice 2026-08-28, after it seemed to work unpowered); the ship welders, grinders and drills use `Defense`.
- `IdlePower` must stay above 0. ToolCore treats a block whose required power is 0 as powered, even on a dead grid, so a 0 idle draw lets the turret run with no power.
- The weld beam is the cyan one and the grind beam orange-red. Each mode plays its own effect at the emitter, the beam and a hit effect.
- `NonFriendlyMult` is the share of grind speed ToolCore takes off on hostile and neutral grids (added 2026-08-25). Grind mode has 0.25, so it grinds them at 0.75x; the owner asked for 50% on enemy blocks. Weld mode's 1 does nothing, because ToolCore applies the setting to grinding only. Check the SBC before quoting a figure.
- The beam is a line, not a sphere, for the reasons in [salvage-beam-turret.md](salvage-beam-turret.md).

## 4. Settled balance

- Welder and grinder reach is about double the vanilla tools': welders 4.0 m large and 2.3 m small, grinders 2.8 m and 2.6 m. Drill cutouts grow only a little, to 2.1 m large and 1.5 m small. The Advanced Ship Drill cuts wider than those but narrower than vanilla's Prototech drill (the SBC has the current radius).
- The Advanced Ship Drill is the 3-UP drill class and needs Prototech machinery.
- The old plan to disable the small-grid welder (radius 0.1, a rule from GVK_Settings) was not carried into the new tools; the small welder works at 2.3 m.
- The tool tweaks from GVK_Settings are carried over here. GVK_Settings' `CubeBlocks_Tools.xml` still holds its own copy for the vanilla blocks beside the ore detector ranges, and still sets the vanilla small welder to 0.1 where this mod sets 1.3.
