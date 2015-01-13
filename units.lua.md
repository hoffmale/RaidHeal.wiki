Usage: get a unit description table via `Units.getUnit(unitID)` or simply `Units[unitID]`. A unit description table has several fields corresponding to their current ingame statistics.

Example:
`Units.player.HP` <-- current HP of the player
`Units.target.HPMax` <-- maximum HP of the current target

To speed up multiple requests per frame, each call gets cached. To clear all cached requests it is recommended to call `Units.clear()` once at the beginning of each frame.