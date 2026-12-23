# LC Graphics Engine: Overview and Priorities
Updated 23 December 2026, for v0.24.38

## Overview
A procedural 3D engine (three.js) for a grimdark sci-fi setting: buildings, vehicles, defences, characters and space units, viewed in a studio, plus an open world.

| Area | Where it stands |
|---|---|
| Human characters | 16 variants modelled with faces, clothing, armour and equipment |
| Space Marines and Orks | Unchanged in the latest work |
| Open world | Terrain streaming, roads, settlements, defences, guards, townspeople, road vehicles, animals |
| Population | Registry, faction relations, spawn/death events, save and load of actors |
| Vehicles, defences, space | Vehicle priorities 1-3, defence items 1-10, space platform and orbital mines built (as of v0.23.80) |
| Tests | 356 of 356 passing |

## Priorities
Order is a recommendation, except where it says it is your rule or order.

### 1. Fix what shows in the open world
- [ ] Keep trees out of settlements
- [ ] Replace placeholder townspeople, vehicles and animals with low-detail models
- [ ] Stop them passing through buildings and each other
- [ ] Simulate distant actors less often

### 2. Prove it runs on the target device
- [ ] Test on a physical Android phone
- [ ] Profile a large population over a long session
- [ ] Check the look in the browser across the main pages

### 3. Finish the characters
- [ ] Long coats still stretch at a full run
- [ ] Bring the Space Marine up to the standard of the human figures
- [ ] Make surface wear and cloth movement work on the new figures

### 4. Vehicles, then buildings (your order, 22 December)
- [ ] Finish the vehicles
- [ ] Then the buildings
- [ ] Update generators that still use old shapes (v0.23.80 note, not rechecked)
- [ ] Use or remove the six unused textures (v0.23.80 note, not rechecked)

### 5. Game integration
- [ ] Full game saves: player, gates, quests and inventory (only population is saved today)
- [ ] Connect the engine to the full game

### Before publishing or selling
- [ ] Rename Games Workshop names, including "Space Marine"
- [ ] Redesign Aquila-like relief, including the winged skull on the Space Marine

## Standing rule
200,000 triangles is the general ceiling per asset.

## Not verified
- Older items marked "v0.23.80 note" may already be done.
- Infantry rescaling from those notes looks addressed: humans measure about 1.74-1.87 units tall and the Space Marine 2.28. Confirm the scale is what you want.
