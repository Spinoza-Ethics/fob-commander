F.O.B. COMMANDER

Subscribe to mod on Steam:https://steamcommunity.com/sharedfiles/filedetails/?id=3634662385

Subscribe to required dependency:https://steamcommunity.com/workshop/filedetails/?id=450814997

Or SETUP Manaully
1. Create and save a scenario in Eden Editor.
2. Copy all files from Public Or Dev Branch into the saved scenario folder.
3. Place 1 playable unit.
4. Put `execVM "playerLocalInit.sqf";` in the unit's init box.
5. Start mission.

[![Fob-Commander.png](https://i.postimg.cc/g0MQSdgL/Fob-Commander.png)](https://postimg.cc/CZqcdyTw)

HOW TO PLAY
- Build an F.O.B. to establish a base (do not manually place NATO flags).
- Use the F.O.B. map to pick missions and spawn vehicles, and the F.O.B. NATO flag for supports.
- Complete objectives to earn XP and Field Credits (FC) and rank up.
- Use `sitrep` to check status, place the support radio on the ground to use it, and interact with a campfire to skip 4 hours.
- Lower the enemy flag via scroll wheel after completing an objective to clear assets and preserve FPS.

MISSIONS
Objectives cannot be canceled. Lower the enemy flag via scroll wheel to remove the marker and assets (enemies/vehicles remain; recommended after missions for FPS).

- Ammo Cache: Destroy 1-2 ammo caches.
- Anti-Air: Destroy 1-2 AA, Radar, or SAAM units.
- Stolen Vehicle: Interact with 1 NATO vehicle to secure (intact or destroyed).
- Fuel Depot: Destroy 1-2 civilian fuel trucks.
- Radio Tower: Destroy 1 radio tower.
- Eliminate HVT: Kill 1 Enemy Parade Officer.
- Retrieve Intel: Collect 1-2 items (laptop, suitcase, Altis map) within 20m of the flag.
- Downed Chopper: Touch 1-4 pilots/unarmed crew (dead or alive). Optional black box for bonus XP. Clear all active sites to complete.
- Wreck Site: Touch 1-4 unarmed crew (dead or alive). Optional dash cam footage for bonus XP. Clear all active sites to complete.
- Rescue HVT: Touch 1 HVT (scientist, journalist, UAV operator, paramedic; dead or alive). Clear all active sites to complete.
- Logistics: Interact with 1 NATO slingload crate (fuel, repair, ammo, medical) to mark (intact or destroyed).
- Outpost (Early): Interact with green comms station (intact or destroyed). 2-4 loot cases; low XP/FC.
- F.O.B. (Mid): Interact with green comms station (intact or destroyed). Virtual Arsenal; medium XP/FC.
- HQ (Late): Interact with green comms station (intact or destroyed). Virtual Arsenal, heavy enemies; high XP/FC.
- Top Secret (End Game): Salt-lake site. Destroy device; Virtual Arsenal; 2-4 optional HVTs; massive XP/FC. Lower the flag afterward for FPS.

SYSTEMS
- F.O.B. Building: Tracked by created NATO flags. Do not manually place NATO flags.
- Sitrep: Shows rank, Field Credits (FC), and status.
- Supports: F.O.B. NATO flag.
- Vehicles & Missions: F.O.B. map.
- Support Radio: Must be on the ground to use.
- Camp: Interact with campfire to skip 4 hours (size scales with group).

RANKS
Recruit: 0 | Private: 100 | Corporal: 250 | Sergeant: 500 | Staff Sergeant: 750
Lieutenant: 1,000 | Captain: 1,500 | Major: 2,000 | Colonel: 3,000
Warlord: 5,000 | FOB Commander: 10,000

EDITING & ISSUES
- Copy classnames in Eden Editor: Right-click -> Log -> Log classes to clipboard. Paste into `fobBuildScript`, `playerFaction`, or `rankInit`.
- Incompatible with mods that wipe scroll-wheel actions (including Just Build).
- Retry mission generation if it fails to find a safe position.
- Recommended mod: DRONGO DYEL.
