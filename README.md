<p align="center"><a href="https://titan.tf"><img src=".github/banner.webp" alt="Freak Fortress x10: the Minigun and its boosted stats beside Saxton Hale, the boss" width="100%"></a></p>

# Freak Fortress x10

The weapon balance from titan.tf's Freak Fortress x10 server, as a SourceMod plugin and config for Team Fortress 2. Players on RED get boosted x10-style weapons tuned to fight a [Freak Fortress 2](https://github.com/50DKP/FF2-Official) boss, while the boss keeps Freak Fortress 2's own balance.

A straight x10 makes a boss round fall apart: the players melt the boss in seconds, or the boss's own weapons get multiplied too. titan.tf's list rebalances each weapon for boss fights instead: 35 weapon types and 142 single weapons, 177 entries and about 960 stat changes in all.

Weapons are the ones titan.tf ran. Sister repo: [Weapon-Multipliers](https://github.com/titantf/Weapon-Multipliers) (x100, x1000 and x-1).

## What's in it

| File | What it is |
| --- | --- |
| `configs/x10.vshff2.txt` | **titan.tf's Freak Fortress balance.** Every entry here wins over the standard x10 list. |
| `configs/x10.default.txt` | The standard TF2x10 weapon list, unchanged. It only fills in weapons the Freak Fortress list doesn't cover. |
| `scripting/tf2x10_redonly.sp` | The TF2x10 plugin with titan.tf's change: the x10 spawn extras (Vita-Saw über and clip fixes) go to RED only, so the boss team never gets them. |
| `cfg/sourcemod/plugin.tf2x10.cfg` | The settings titan.tf ran. |

How a weapon gets its stats: the plugin looks for the weapon's item id in the Freak Fortress list, then its weapon type (for example `tf_weapon_minigun`). Only if neither is there does it use the standard x10 list. Boss players are skipped entirely while Freak Fortress 2 or VS Saxton Hale is running.

Two examples from the Freak Fortress list:

```
"tf_weapon_minigun"
{
	"aiming movespeed increased" "1.75" //+75% movement speed while revved
	"maxammo primary increased" "5" //+400% Primary Ammo
	"weapon spread bonus" "0.8" //+20% More Accurate
	"fire rate bonus" "0.8" //+20% Firing Speed
	"minigun spinup time decreased" "0.5" //-50% Spinup Time
}
"tf_weapon_medigun"
{
	"heal rate bonus" "1.65" //+65% Heal Rate
	"overheal decay disabled" "1"
	"uber duration bonus" "8"
	"overheal bonus" "2" //+100% overheal bonus
	...
}
```

## Install

You need a TF2 dedicated server with:

- [SourceMod](https://www.sourcemod.net/) 1.11 or newer
- the [TF2Items](https://github.com/asherkin/TF2Items) extension
- the [TF2Attributes](https://github.com/FlaminSarge/tf2attributes) plugin
- Freak Fortress 2 (or [FF2 Rewrite](https://github.com/Batfoxkid/Freak-Fortress-2-Rewrite), which titan.tf ran last), or VS Saxton Hale

Then:

1. Download `freak-fortress-x10.zip` from the [latest release](../../releases/latest). Every push to `main` builds it fresh.
2. Unzip it into the server's `tf/` folder. It adds:
   - `addons/sourcemod/plugins/tf2x10_redonly.smx`
   - `addons/sourcemod/configs/x10.default.txt` and `x10.vshff2.txt`
   - `addons/sourcemod/gamedata/tf2items.randomizer.txt`
   - `cfg/sourcemod/plugin.tf2x10.cfg`
3. Change the map or restart the server.

The plugin switches to the Freak Fortress list by itself when Freak Fortress 2 or VS Saxton Hale is on. To force it, run `sm_tf2x10_setmod vshff2` (titan.tf put this in its Freak Fortress map config).

Don't run it next to the normal `tf2x10.smx`: both use the same commands and settings.

To build it yourself, compile `scripting/tf2x10_redonly.sp` with `spcomp`, adding `scripting/include` to the include path. The build stops with an error if the Freak Fortress 2 include is missing, because without it the boss checks are left out.

## Settings

Set these in `cfg/sourcemod/plugin.tf2x10.cfg`. Values are the ones titan.tf ran.

| Cvar | titan.tf value | What it does |
| --- | --- | --- |
| `tf2x10_enabled` | `1` | Turns the mode on or off. |
| `tf2x10_gamedesc` | `1` | Shows the mode in the server browser's game column. |
| `tf2x10_includebots` | `0` | Gives bots the boosted weapons too. |
| `tf2x10_healthcap` | `9999999` | Highest health a player can reach. `-1` removes the cap. |
| `tf2x10_crits_diamondback` | `10` | Crits after a sap with the Diamondback. |
| `tf2x10_crits_fj` | `10` | Crits after a Frontier Justice kill. Half for assists. |
| `tf2x10_crits_manmelter` | `10` | Crits after the Manmelter puts out a teammate. |
| `tf2x10_headscaling` | `1` | Heads grow with each head taken by a decapitation weapon such as the Eyelander. |
| `tf2x10_headscalingcap` | `6.0` | Where head growth stops. `6.0` is 24 heads. |
| `tf2x10_zatoichi_sheath_threshold` | `500` | Health needed to sheathe the Half-Zatoichi. |
| `tf2x10_autoupdate` | `0` | Updater support. Leave it off: this repo has no update feed. |

Admin commands: `sm_tf2x10_enable`, `sm_tf2x10_disable`, `sm_tf2x10_recache` (reload the lists), `sm_tf2x10_setmod <name>` and `sm_tf2x10_getmod`.

## Changing the balance

Edit `configs/x10.vshff2.txt`. Each block is a weapon type (`tf_weapon_...`) or an item index, with attribute names from TF2's `items_game.txt`. Keep `"vshff2"` as the first line: the plugin refuses the file otherwise. Run `sm_tf2x10_recache` on the server to load your changes without a restart. The build checks that every list still parses.

## Credits

- **Freak Fortress x10 balance** (`configs/x10.vshff2.txt`) and the RED-only change by [titan.tf](https://titan.tf).
- **TF2x10** by the 50DKP team: Wliu, original developers Isatis and InvisGhost, configs by Mr. Blue and Ultimario. [github.com/50DKP/TF2x10](https://github.com/50DKP/TF2x10)
- **Freak Fortress 2** by the FF2 team. Its include is in `scripting/include/freak_fortress_2.inc`, from [FF2-Official](https://github.com/50DKP/FF2-Official) with a one-line fix so it compiles on SourceMod 1.11 and newer.
- **VS Saxton Hale**: its include is in `scripting/include/saxtonhale.inc`, unchanged.
- **More Colors** by Dr. McKay. Its include is in `scripting/include/morecolors.inc` (needed by the Freak Fortress 2 include).
- **TF2Items** by AzuiSleet and Asher Baker (asherkin), **TF2Attributes** by FlaminSarge, **Updater** by GoD-Tony. Their includes are in `scripting/include/`.
- **Banner**: Saxton Hale and the Minigun icon are Valve's Team Fortress 2 art, from the [Official TF2 Wiki](https://wiki.teamfortress.com). The numbers on its card come from `configs/x10.vshff2.txt`.

## Licence

GPLv3, see [LICENSE](LICENSE). SourceMod plugins are distributed under the GPLv3, and the third-party code above keeps its authors' credit.
