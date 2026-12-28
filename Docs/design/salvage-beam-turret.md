---
title: Heavy Salvage Beam Turret
covers:
  - ModScripts/GVK_SalvageTurretClearance.cs
  - Content/Data/CubeBlocks_GVK_Tools.sbc
  - Content/Data/GVK_EntityComponents.sbc
checked: 2026-12-28
---

# Heavy Salvage Beam Turret

A large-grid ToolCore turret (`GVK_LargeSalvageBeamTurret`) that welds projections and grinds wrecks with a beam, out to 250 m, for rovers and forward bases.

![The turret on an armor deck in game, beside a battery](salvage-beam-turret/turret.jpg)

A turret like this invites bunkering: sunk into an armor well or under an overhang, firing through a slit. GVK enforces rules in the block, never by a written rule an admin must referee, so the turret checks its own surroundings, switches off when they are closed in, and shows the player what to fix.

## The beam

| Setting | Weld | Grind |
| --- | --- | --- |
| Work order | Backward: fills a projection from the back, so the inside is built before the hull closes | Forward: takes the first block on the line, so armor comes off before the inside |
| Speed on non-friendly grids | 1x | 0.75x (`NonFriendlyMult` 0.25 is the share ToolCore takes off) |
| Hurts characters | No | No |

Neither mode hurts players, creatures or NPC astronauts: ToolCore's damage line runs the full 250 m with no check for walls or terrain, so a hurtful beam would reach people behind cover (owner, 2026-12-28).

Both modes reach 250 m and never work the turret's own grid. The turret turns 45 and elevates 30 degrees a second, from -30 to 125 degrees. The other ToolCore settings (power, resource group, beam colours) are explained in [ship-tools.md](ship-tools.md).

**Line beam, not a sphere** (`EffectShape` Line, `WorkOrigin` Emitter). A work sphere at the hit point was rejected:
- it reaches through armor, grinding the inside while the skin stays whole;
- it welds in clusters, sealing unfinished blocks inside, and hollows wrecks into grid splits and Havok load;
- blocks the beam never touches get worked;
- a sphere query on a big grid costs more than one ray.

## Clearance rule

The turret needs **at least 5 of 8 sight lanes open** and a **fully clear 5x5x5 sky**. Layers count up from its bottom cell:

| Layer | Height above the deck | Checked |
| --- | --- | --- |
| Y=0, the base | 0 to 2.5 m | Nothing, so the base can be built into a deck, cab or hull |
| Y=1 to 3 | 2.5 to 10 m | 8 sight lanes |
| Y=4 to 8 | 10 to 22.5 m | Sky: all 125 cells empty |

"Up" and "front" are the block's own, so a sideways turret checks a sideways sky.

### Sight lanes
- The lanes run front, back, left, right and along the 4 diagonals. At each layer a lane is the 2 cells 1 and 2 steps out, to the edge of a 5x5 area.
- Any counted block in one of those cells closes the layer, whatever its shape or collision: passages, window frames, railings, lights, panels and doors (open or shut) all count. A lane is open only if all 3 layers are.
- A diagonal is also closed by blocks on **both** sides of its line at one layer, at (dx, 0) or (2dx, dz) and at (0, dz) or (dx, 2dz). One side alone, or both sides at different heights, leaves it open.
- In practice: 2 columns on the turret's faces pass and 3 fail; a wall on one side (3 lanes) passes and walls on two sides fail; a ring of passages switches it off once 4 lanes are closed. Deck plates and catwalks in the base layer pass.

**Why cells, not a ray or a volume:** a physics ray saw only collision, so hollow blocks (a passage facing the turret, window frames, catwalks) walled it in and passed (owner, 2026-11-28). A blocked-cell allowance over a volume counted a thin floor panel as a whole block, yet passed columns on all 4 faces (owner, 2026-11-07).

### Which blocks count (owner, 2026-11-07)
- **The turret's own grid:** every block but the turret itself.
- **Its rotor, hinge, piston and suspension subgrids**, whoever owns them.
- **Any other grid of the turret's owner or the owner's faction**, small grids included, so a separate roof, hangar or docked shell counts. A grid belongs to its first big owner. A grid with none (armor only) belongs to whoever built the first block it lists, cached per grid [SOFT for grids built by several players].
- **Not counted:** other factions' grids, allies included, so nobody outside the faction can switch a turret off by parking beside it; NPC grids and grids built by nobody (ships, wrecks, debris); projections; terrain; people.
- A multi-cell block fills every cell it covers. Another grid's cells are mapped into the turret's cells by their centres.

Counting every grid nearby was rejected because an enemy or a passing player could then switch the turret off.

### Exemptions and limits
- A turret owned by an NPC (an owner with no Steam ID) is exempt, so encounter builds can recess it. A player who takes it over is checked.
- An unowned turret is not exempt, but only its own grid and subgrids count for it.
- Projected turrets are not checked.

## When the check runs
The server switches the turret off and back on; each client works out its own Control Panel text and wireframe.

| Trigger | When |
| --- | --- |
| Spawn, paste, unhangar, load | At once, and again about 1.7 s later |
| Block added or removed on the turret's grid, split or merge | Within 1.7 s, and again 1.7 s later, since a split or merge can still be settling |
| Player or timer switches it on | At once (`EnabledChanged`), so it can't be forced on inside a bunker |
| A counted grid nearby comes, goes, changes block count, or moves more than 10 cm or about 0.6 degrees | Within 1.7 s (these raise no events on the turret's grid) |
| Owner changes | Within 1.7 s |
| Safety net | Every 60 s |

A merge moves the turret onto the other grid with a new position and orientation, so the script rebinds its events and recomputes the bottom cell.

A turret the rule switched off comes back on when cleared, after a restart too: the flag is kept in the block's mod storage (GUID registered in `Content/Data/GVK_EntityComponents.sbc`). A turret the player switched off stays off.

## What the player sees
- **Control Panel:** online, obstructed or NPC (not enforced); the reason (lanes, sky or both); open lanes and which are blocked; blocked sky cells; and which grids count.
- **Show Clearance Zone** toggle: a box on every lane cell (48), green or red per lane and layer, and one 12.5 m sky box, blue or red. It draws within 50 m of the camera. A diagonal closed corner to corner shows red on its own cells, though the blocks sit beside them.

## Performance
The server must hold 60 TPS with many turrets:
- The sky offsets are built once, the lists and the 5x5x8 occupancy array are shared, and a check allocates no lists, LINQ or closures.
- A check reads 200 cells of its own grid. For each nearby counted grid it reads that grid's cells in the area or all its blocks, whichever is fewer. Lanes then read the array, with no physics.
- A dedicated server only needs the verdict, so it skips the lanes when the sky fails and stops once 5 lanes are open or 4 blocked.
- Other factions' and NPC grids are left out of the movement watch too, so they cost no checks.
- `tests/live/scenarios/clearance-cost.txt` measured about 1 us a tick for one turret and fails above 50 us. Set `TimingLog` to true in a local build to log time per check.

## Code and engine traps
- **Position is the centre cell, not the bottom one** (`Center` defaults to `(Size - 1) / 2`). The script steps down `Center.Y` cells to the bottom cell; using `Position` puts every zone a cell too high.
- **Height comes from the definition.** A block taller than 4 starts the sky right above itself and adds lane layers. The model sits at the centre of the bounding box, so each extra cell of `Size` Y needs another -1.25 `ModelOffset` Y.
- **ToolCore can leave the beam invisible** after a turret is switched back on, while it still works blocks. Three ticks after re-enabling, the script flips ToolCore's `ToolCore_TrackTargets` off and back, which resets its effect triggers. ToolCore raises `Trigger.Firing` only when the turret's aim state changes and keeps that state while the block is off [SOFT as the cause].

## Model
- 1x4x1 large blocks with `ModelOffset` Y -1.25: a cargo-container base with 5 conveyor ports, a turning canister, and a hidden elevation part that carries the beam emitter.
- The antenna tip is about 9.5 m above the deck, inside the block. The block is 4 tall so that no player block can sit in the antenna's space.
- Known limit: above about 40 degrees elevation the beam starts inside the canister (kept by the owner's choice, 2026-11-07).
- Blend file, build scripts and the model's own design notes: [Source/SalvageBeamTurret](../../Source/SalvageBeamTurret/design.md).
