### Witch Ban Ranges
* witches can only spawn from 50% to 85% distance of each map

### Entity Type Fixes
* Converted all `prop_physics_multiplayer` entities to `prop_physics` entities.
    * Some custom campaigns used this redundant entity type that serves no purpose in L4D2, which was preventing the physics prop changes below from being applied to them.

### Item Density Fixes
* Fixed maps setting item density to **0** for the following items:
    * Ammo Piles (now set to **2**)
    * Pain Pills (now set to **1**)
> **Developer Note:** This was preventing some maps from spawning these items naturally, despite having spawn points for them.

### Weapon Spawns
* any weapon spawn that is designated as a sniper only spawn will no longer spawn as a CS sniper (AWP & SCOUT).
	* The CS snipers will still be in the game, but don't expect to see them in locations where you would expect a sniper rifle to spawn, such as in the tower on Death Toll map 3 or at the campsite in Blood Harvest map 3

### Clip / Trigger Fixes
* Removed `func_playerinfected_clip` and `func_playerghostinfected_clip` entities (invisible infected-only walls).
* Converted `trigger_hurt_ghost` entities into regular `trigger_hurt` entities.

### Pill Cabinet Limit
* Pill cabinets are limited to a maximum of **2** pills.

### Door Prop Fixes
* Fixed porta potty doors being unbreakable before they have been opened.
    * Spawning inside the openable porta potties is now viable, and they cannot be exploited by the survivors.
* Replaced an exploitable door model with the damaged version, to prevent survivors from climbing on it.

### Hittable Fixes
* Prevented hittable props from fading out over far distances.
    * This was especially noticeable on lower graphics settings where hittables would start fading out sooner.

### Item Pickup Fix
* Prevented melee weapons, pills and other item spawns from having more than 1 pickup.

### Competitive Item Spawns

### Junk Prop Cleanup

### Immovable Physics Props

### Prop Collsion Fix
* Removed collision from a few physics props to prevent players from getting stuck on them.
