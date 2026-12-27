Русский: [README.md](README.md)

# gwd_glowsticks - "Glowsticks"

A GlobalWar addon: chemical light sticks of four colors. A port of the [Glowsticks](https://www.moddb.com/mods/stalker-anomaly/addons/glowsticks)
addon for Anomaly with all its assets: models, hands animations, sounds, icons, the glow shader. No base file is replaced.

**Needs the GlobalWar engine with the `CFlashlight` class (D_FLALIT)** - a light device in the left hand; with an older
engine the class is not registered and the glowsticks do not work.

## How to play

- **A glowstick** (`gwd_glowsticks_green` - green, `gwd_glowsticks_orange`, `gwd_glowsticks_red`,
  `gwd_glowsticks_blue`) is a device of the detector slot. The detector key takes it into the left hand, it lights
  everything around (with a pistol or a knife in the right hand and while aiming too).
- **The charge** is the condition of the item: it goes down while the glowstick is in the hand or lies on the ground
  (green ~20 real minutes, orange ~50, red ~60, cyan ~30). The colors differ in range and brightness too.
- **Throw**: hold "Use" (F by default; the settings can switch it to "Weapon function"). The glowstick flies where you
  look, falls with physics and shines on the ground; the next glowstick of the same color (or any other) is drawn.
- A glowstick **dropped from the inventory** lies on the ground shining as well.
- **Pick up** a burning glowstick: "Use" looking at it up close - it comes back with the charge it has left.
- A dead glowstick vanishes after `despawn_sec` seconds (120 by default). A shot breaks a glowstick on the ground.
- **Where to get:** technicians, killed stalkers (the chance by rank, the color by community), stashes.
- **Saves:** thrown glowsticks are saved with their charge. The aliases in `gwd_glowsticks/legacy_1_0.ltx` keep
  items and lamps from 1.0.0 saves available.
- For testing: the console command `gwd_glowsticks_give` - one glowstick of every color.

## Settings (the "Glowsticks" tab)

`throw_func` (throw with "Weapon function", off), `throw_force` (5-20, 8), `loot_pct` (0-200, 100), `stash_pct` (0-50,
10), `despawn_sec` (10-600, 120).

## How it works

See README.md (Russian): the engine class `CFlashlight` (a detector that lights from `fire_bone` while shown), the
class registration in `on_register_classes`, the hands animations in `meshes\globalwar_weapons\wpn_hand_animations`, a
thrown glowstick as a hanging lamp `gwd_glowsticks_lamp` with physics and the binder `gwd_glowsticks_lamp`, the shader
`models\selflight_glowstick` for every render.

## Differences from the original

No flashlight flicker at the Brain Scorcher / X-16, no starting loadout and no camera animation of the throw. The burn
times in the descriptions follow `power_drain` (they differed in the original).

## Removal

The items and the thrown glowsticks stay in the save: without the addon such a save does not load (as with the original).

## Credits

The original - Lucy (script) and Blackgrowl (assets); the glowstick model - Dead Air Team, the HD model - Briggs (edited
by Blackgrowl), smoothing - PYP, the icons - Cr3pis, the Russian translation - Thundervision. The license of the
original: free use with credit, no selling. The port to GlobalWar - the GlobalWar team.
