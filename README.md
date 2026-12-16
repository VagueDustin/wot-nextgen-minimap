<div align="center">

<img src="art/cover.png" alt="NextGen Minimap: a modern battle minimap for World of Tanks. The minimap shows tanks as clean class icons with names and health bars, two front lines where the teams meet, range circles, and a base under capture with its countdown." width="100%">

# NextGen Minimap for World of Tanks

**A modern battle minimap that shows you the whole fight at a glance: clean marks with names and health, where the enemy was last seen, live front lines where the teams meet, and motion that tells you what just happened without reading a thing.**

<a href="https://github.com/VagueDustin/wot-nextgen-minimap/releases/download/v0.12.1/NextGenMinimap-0.12.1-Setup.exe"><img src="art/badges/download.svg" alt="Download the Windows installer"></a>
<a href="https://github.com/VagueDustin/wot-nextgen-minimap/releases/download/v0.12.1/vaguedustin.nextgenminimap_0.12.1.wotmod"><img src="art/badges/download-wotmod.svg" alt="Download the .wotmod file for a manual install"></a>
<a href="https://github.com/VagueDustin/wot-nextgen-minimap/releases/download/v0.12.1/vaguedustin.nextgenminimap.hdmaps_1.0.0.wotmod"><img src="art/badges/download-hdmaps.svg" alt="Download the optional HD maps pack"></a>
<a href="https://github.com/VagueDustin/wot-nextgen-minimap/releases"><img src="art/badges/releases.svg" alt="All release files"></a>

Version 0.12.1 · World of Tanks 2.4.2.1 · settings in Aslain's Mod Menu · free

0.12.1 is still an early version. Found a problem? Tell me.

</div>

---

## The minimap, rebuilt

The game's minimap is one of the oldest parts of its interface. It shows dots. It doesn't tell you where the fight is, who is winning it, or how long ago that enemy went dark.

NextGen Minimap takes its place. It is built on the game's modern HTML interface, not Flash, and it replaces no game files. Every tank has a clean class icon, its name and its health. Enemies that go dark stay where you last saw them, with a timer. A live line shows where the teams meet, and which way each flank is going. Hits, kills, spots and pings all move, so a glance tells you what changed.

<img src="art/battle.gif" alt="The minimap in a battle: tanks move, a hit flashes, an enemy is spotted and lost, and the front line shifts." width="100%">

<table>
<tr>
<td width="50%"><img src="art/overview.jpg" alt="The opening of a battle: both teams by their bases, names next to every icon, range circles round your own tank." width="100%"></td>
<td width="50%"><img src="art/late.jpg" alt="Late in a battle: two front lines with health balance numbers, destroyed tanks as grey crosses, last seen enemies with their timers." width="100%"></td>
</tr>
<tr>
<td width="50%"><img src="art/zoom.jpg" alt="The map enlarged to the middle of the screen with Ctrl, every tank named with its tier, quick buttons beside it." width="100%"></td>
<td width="50%"><img src="art/alt.jpg" alt="Alt held: the grid with its square names, and every tank's name and tier." width="100%"></td>
</tr>
</table>

## New in 0.12.1

- **The kill feed is part of the map now.** A tray as wide as the minimap stands on its top edge, the spotted bar in its foot, with larger lines: the killer on the left, the destroyed tank on the right, the sign between them always in the same place. Lines unfold as they come, the two tanks slide in and meet, a cross stamps on the destroyed one, and your own kills get a gold sweep.

## New in 0.12.0

- **The game's own team colours.** Green and red are now exactly the shades the game itself uses, and purple for the enemy with the game's colour-blind setting.
- **Your own team colours.** Turn on "My own team colours" and pick any colour for your team and for the enemy. Icons, names, health bars, front lines and the kill feed all take them.
- **Grid always on**, if you would rather not hold Alt for it.

## New in 0.11.0

- **Kill feed.** With the mod on, the game's own "X destroyed Y" messages above the minimap were hidden under it. They are back, drawn above the map: the killer's tank and player, how the tank went (shot, rammed, drowned, fell), and the destroyed tank and player, each in team colour. Your own kills stand on gold, your own tank going down on white. Each line slides in on a flash, newest next to the map, and fades after a few seconds.
- **The game's other battle messages** come back in the same place, in the game's own words and colours: bases being captured, equipment ready, damage to team mates.
- **Installs into the right folder.** The installer now reads the game's version from the game itself, so a leftover folder for another game version cannot catch the install.

## New in 0.10.0

- **Pings and call-outs you can read.** Each kind of ping and call-out has its own mark, and a count when team mates reply.
- **Base calls.** "Attack" and "defend" calls pulse on the base itself.
- **Artillery hit marks**, where enemy shells landed, when the game's own setting for them is on.
- **Your own tank.** It flashes when hit and leaves a white wreck where it died. After you are destroyed, your range circles no longer follow the team mate you are watching.
- **Your kills** get a gold mark.
- **The enlarged map** shows names and tiers without Alt, and the distance from your tank to the cursor.
- **Smoother front lines**: far less popping in and out, at half the drawing cost.
- **More settings**: icon size, name size, map brightness, enlarged map size, and how long last seen positions stay.
- **It steps aside** for Tab, the kill cam, and battle types that have a map of their own.

---

## What it shows

### Tanks

<img src="art/overview.jpg" alt="Both teams at the start of a battle, each tank a class icon in team colour with its name to the right and a health bar under it." width="100%">

- **The game's class shapes, in team colour**, sized by class as on the game's own map: heavies largest, lights smallest.
- **Names to the right of each icon**, with a dark shadow that hugs the letters, so they stay readable on any map without a box behind them.
- **A health bar under every tank.**
- **Tiers in Roman numerals** while you hold Alt or enlarge the map.
- **Seven fonts** to choose from for the names: three the mod brings, and the game's own four.

### Last seen

An enemy that goes dark stays where it was last seen, hollow and dim but still in its team colour, with the time since you saw it under it. You choose how long it stays: until it is seen again, or 30 seconds, 1 or 2 minutes.

### Destroyed tanks

A cross where each tank was destroyed. It fades from team colour to grey over a minute, so you can see where the latest fighting was. Hold Alt and they come back in full colour.

<img src="art/kills.jpg" alt="Late in a battle with several tanks destroyed: the one you destroyed carries gold ticks round its cross." width="100%">

Tanks you destroyed yourself get a gold mark.

### Front lines

<img src="art/late.gif" alt="Front lines late in a battle: chevrons drift along each line towards the side that is losing ground, and the numbers change as tanks trade damage." width="100%">

A line where the two teams meet, worked out from the tanks the map shows and from the health both teams have left. Small chevrons drift along it towards the side that is losing ground there. When the battle has split into two or more flanks, each one shows its own health balance, so you can see which flank needs you.

The lines only use what the game already tells you: the tanks on your map and each team's total health. An enemy you have never seen is never placed on the map.

### Your own tank

- **A small top-down tank**: the hull points where you drive, the turret where your gun points.
- **Range circles** for your view range, the maximum view range and the draw range, in thick dashed rings you can see on any map. Hold Alt and each circle is labelled.
- **Your view**, a cone out to the maximum view range.
- **A trail** behind you, fading, of where you just drove.
- **Hits** flash on your tank, and when you are destroyed, a white wreck stays where you died.

<img src="art/death.gif" alt="Your own tank is destroyed: a blast, then a white wreck stays on the map and the view moves to a team mate." width="100%">

### Bases

A disc in team colour with a white flag. When a base is being captured, it turns dark with the time left to capture in white, counting down, inside a ring in the capturing team's colour. "Attack" and "defend" calls pulse on the base.

### Spotted

When an enemy sees you, a bar along the top of the map flashes in and fills for as long as you are likely to stay lit.

### Kill feed

<img src="art/feed.jpg" width="560" alt="The kill feed as a tray on the minimap's top edge: kills with both tanks and players, a base capture and a repair kit ready, the spotted bar at its foot">

Every destroyed tank as a line in a tray on the map's top edge, with the game's other battle messages among them, the newest at the bottom right above the spotted bar. While you hold Ctrl, the tray moves beside the enlarged map so it never covers the quick buttons.

### Pings, call-outs and artillery

<img src="art/pings.jpg" alt="Every kind of ping and call-out at once, with reply counts, attack and defend calls on the bases, and enemy artillery hit marks." width="100%">

Every ping and call-out has its own mark, and the number of team mates who replied. Enemy artillery hit marks show where shells landed, when the game's own setting for them is on. (This picture puts every kind on the map at once. In a battle there are only ever a few.)

---

## In motion

**Hold Alt** for the grid with its square names, every tank's name and tier, labelled circles, and destroyed tanks back in full colour.

<img src="art/alt.gif" alt="Alt pressed and released: the grid and the names sweep in, then fade out." width="100%">

**Hold Ctrl** and the map grows to the middle of the screen, every tank named with its tier. Click it to ping, as on the small map. Quick buttons beside it switch front lines, destroyed tanks, last seen positions, health bars and your trail on or off without leaving the battle, and a read-out at the cursor gives its distance from your tank.

<img src="art/zoom.gif" alt="Ctrl held: the map grows from the corner to the middle of the screen with names and tiers, then goes back when Ctrl is released." width="100%">

<img src="art/cursor.jpg" alt="The enlarged map with the cursor over it, showing the distance from your tank." width="100%">

### HD maps (optional)

The game's map pictures are made for a small corner of the screen, so they go soft once the map is enlarged. The HD maps pack is a second, optional file: the game's 93 map pictures (70 maps and their variants) redrawn at 2048 x 2048 by an AI upscaler, shown only while the map is enlarged with Ctrl. The small map in the corner keeps the game's own picture.

- About 82 MB, all pictures and no code. The installer downloads it from this page and puts it in for you, unless you untick it.
- Without it, the enlarged map uses the game's own picture, and everything else works the same.
- The pictures are Wargaming's own maps, only upscaled.

---

## Settings

A page in Aslain's Mod Menu, under NextGen Minimap. Every setting has a picture in its information bubble, and a preview at the top of the page shows what you just changed. Everything but the main switch applies at once, also in the middle of a battle. Without a Mod Menu the mod still works, with the defaults below.

| Setting | Default | What it does |
| --- | --- | --- |
| Enabled | on | The whole mod. Off: the game's own minimap. |
| Front lines | on | The lines where the teams meet. |
| Last seen positions | on | Enemies that went dark, where they were last seen. |
| Keep last seen positions | until seen again | Or 30 seconds, 1 minute, 2 minutes. |
| Destroyed tanks | on | The crosses. Off: the blast still plays, then nothing is left behind. |
| Health bars under icons | on | Off: the game's own "HP on the minimap" setting decides. |
| My trail | on | The fading line behind your tank. |
| My own team colours | off | Your own colour for your team and for the enemy, from two colour pickers. Off: the game's colours. |
| Class colour | off | Adds the class colour on a dot at the icon's corner or on the health bar. Icons stay in team colour. |
| Font for tank names | Saira Condensed | Saira Extra Condensed, Fira Sans Extra Condensed, or one of the game's four. |
| Map picture brightness | 72% | 30% to 100%. |
| Icon size | 100% | 70% to 150%. |
| Name size | 100% | 70% to 150%. |
| Enlarged map size | 86% | 40% to 90% of the screen's smaller side. |
| Spotted bar | on | The bar along the top of the map. |
| Kill feed | on | Destroyed tanks as lines above the map. |
| Other battle messages | on | The game's other messages in the same place. |
| Enlarge the map with Ctrl | on | |
| Names and tiers on the enlarged map | on | Off: the enlarged map shows what the small one does. |
| Quick buttons beside the enlarged map | on | |
| Grid always on | off | The grid and its square names without holding Alt. |
| Opening animation | on | The map draws itself in when the battle loads. |
| Record replays (for tuning) | off | While you watch a replay, saves what the minimap is told to `mods/nextgenminimap_rec` in the game folder, a few MB per battle. Nothing is recorded in a live battle. I use it to tune the front lines. |

The map's size and transparency, which circles show, tank names and artillery hit marks follow the game's own minimap settings, so the game's settings screen and its minimap size keys work as before.

### Colours

Icons are always in your team's and the enemy's colour, in the game's own green and red. With the game's colour-blind setting on, the enemy turns purple here as well.

Prefer other colours? Turn on "My own team colours" and pick one for your team and one for the enemy. They are used everywhere on the map and in the kill feed, also over the colour-blind setting. Platoon mates stay gold.

<img src="art/owncolours.jpg" width="400" alt="The minimap with my own team colours: my team blue, the enemy orange.">

<table>
<tr>
<td width="50%"><img src="art/cb.jpg" alt="The minimap with the game's colour-blind setting on: enemies are purple." width="100%"></td>
<td width="50%"><img src="art/classbar.jpg" alt="The minimap with the class colour on the health bars: pink heavies, yellow mediums, pale green lights, blue tank destroyers." width="100%"></td>
</tr>
</table>

Want to tell classes apart by colour too? Turn on "Class colour" and it adds them on a dot or the health bar: heavy pink, medium yellow, light pale green, tank destroyer blue, artillery lilac.

### Trim it down

Every part can be switched off on its own. This is a late battle without the front lines:

<img src="art/nofront.jpg" alt="Late in a battle with the front lines switched off." width="100%">

And it stays readable at the game's smallest minimap size:

<img src="art/small.jpg" alt="The minimap at its smallest size." width="40%">

---

## Install

**The installer (one click).**

1. Close the game.
2. Download [`NextGenMinimap-0.12.1-Setup.exe`](https://github.com/VagueDustin/wot-nextgen-minimap/releases/download/v0.12.1/NextGenMinimap-0.12.1-Setup.exe) and run it.
3. It finds your game, removes older copies of the mod, and, when Aslain's modpack is installed, also copies the mod into Aslain's `Aslain_custom_mods` folder so a clean install does not wipe it.
4. The HD maps tick box is on by default. Ticked, the installer downloads the pack (about 82 MB) from this page and checks it is exactly the file published here before putting it in. Untick it and nothing is downloaded.

The installer is unsigned, so Windows SmartScreen asks once: click "More info", then "Run anyway".

**Or by hand.**

1. Close the game.
2. Download [`vaguedustin.nextgenminimap_0.12.1.wotmod`](https://github.com/VagueDustin/wot-nextgen-minimap/releases/download/v0.12.1/vaguedustin.nextgenminimap_0.12.1.wotmod).
3. Find your game folder:
   - **Steam:** `C:\Program Files (x86)\Steam\steamapps\common\World of Tanks\na` (or `eu`, `asia`)
   - **Wargaming Game Center:** usually `C:\Games\World_of_Tanks_NA` (or `_EU`, `_ASIA`)
4. Copy the file into `mods\<game version>\`, for example `mods\2.4.2.1\`. Use the folder that matches your game's version, even if there's a higher-numbered one. To check the version, open `version.xml`, next to the `mods` folder, and look for the line like `v.2.4.2.1`. If that folder isn't there, create it.
5. Delete any older `vaguedustin.nextgenminimap_*` file from that folder, so two versions don't load together.
6. Optional: download [`vaguedustin.nextgenminimap.hdmaps_1.0.0.wotmod`](https://github.com/VagueDustin/wot-nextgen-minimap/releases/download/v0.12.1/vaguedustin.nextgenminimap.hdmaps_1.0.0.wotmod) (82 MB) and copy it into the same folder.
7. Start the game.

```
World of Tanks\na\
  mods\
    2.4.2.1\
      vaguedustin.nextgenminimap_0.12.1.wotmod
      vaguedustin.nextgenminimap.hdmaps_1.0.0.wotmod   (optional)
```

> [!IMPORTANT]
> Every game patch changes the version folder. After a patch, move the file into the new `mods\<version>\` folder, or run the installer again.

### Using Aslain's Mod Manager?

Aslain's Mod Manager does a clean install by default: every time you update or change your mods, it empties the `mods` folder first, which removes any mod it didn't install itself, this one included. The installer already handles this by copying the mod into `Aslain_custom_mods`.

For a manual install, copy the same `.wotmod` file (and the HD maps file, if you use it) into `Aslain_custom_mods\mods\version\` in your game folder as well (the folder is really named `version`). The manager puts everything in that folder back at the end of each install.

### Updates

Once per game session, in the garage, the mod reads one small file from this page to see whether a newer version is out. If there is one, you get a single notice in the garage's notification centre. It never downloads or installs anything by itself, and it sends nothing about you.

### Uninstall

Run the installer again and press Uninstall, which removes the HD maps too, or delete the `vaguedustin.nextgenminimap_*.wotmod` and `vaguedustin.nextgenminimap.hdmaps_*.wotmod` files from `mods\<version>\` (and from `Aslain_custom_mods\mods\version\` if they are there). The game's own minimap comes straight back. Nothing else was changed.

---

## When it steps aside

A missing minimap is far worse than the stock one, so the mod gives the game's own minimap back rather than leave a gap.

- **It only takes over once it has drawn.** The game's minimap is hidden after the new one has put its first frame on screen, never before.
- **Battle types with a map of their own.** It runs in Random, Grand, Ranked and training battles, Mapbox and Winback. In Frontline, Onslaught, Strongholds and event modes it does nothing and the game's own map stays.
- **It follows the game.** It hides during battle loading, with Tab, in the kill cam, and with the rest of the interface when you switch that off, and it takes no clicks while it is hidden or a menu is open.
- **If something it depends on has changed**, after a game update or because of another mod, it stands down for the battle and gives the game's minimap back.

## Fair play

The map shows what the game's own minimap already tells you, drawn better.

- Enemies appear only while your team has them spotted, and where you last saw them. An enemy you have never seen is never placed on the map, and the front lines never guess where one is.
- No other tank's gun direction, no reload timers, no aim points.
- The kill feed shows exactly the messages the game itself shows, no more.
- Artillery hit marks are the game's own, shown only where shells landed, and only with the game's setting for them on.
- No information from outside the battle: no player statistics, no win chance.
- No telemetry. The only network access is the update notice described above.

It replaces no game files, and it never writes to your saved game settings.

---

## Compatibility

- **Game version:** World of Tanks 2.4.2.1 (NA client tested). Other regions and Lesta are not tested.
- **Other minimap mods** (XVM's minimap, or any mod that replaces or adds to the minimap): switch them off or remove them first. I have not tested it alongside one.
- **Mod Menu:** optional for the map, needed for the settings page. Aslain's Mod Menu is the one I build for.
- **Needs nothing else.** No other mod or library has to be installed.

## What to expect from 0.12.1

This is an early version, and I would rather say so than have you find out.

- **Seen working in the game, in my test versions:** the map itself in place of the game's own, the tank marks and their sizes, your own tank with its turret, the bases, the spotted bar, enlarging with Ctrl, and the front lines in replays.
- **Built and covered by my offline tests, but not yet watched in a real battle:** the team colour settings and the always-on grid (new in 0.12.0), the kill feed tray and its animations (new in 0.12.1), the kill feed and the other battle messages (new in 0.11.0), everything listed under [New in 0.10.0](#new-in-0100), the settings page with its pictures and preview, the quick buttons, and the update notice.
- **Combat zones**: the coloured zones in some pictures here (BRAWL, AMBUSH) are drawn when the game marks them, which I have not yet seen happen in a battle.
- **Not in it yet:** the artillery aim marker on the map, and anything for Frontline, Onslaught or event modes.

The pictures on this page are drawn by the mod's own code from a made-up battle, on a made-up map.

## FAQ

**I still see the game's own minimap.**
Either the battle type has a map of its own (see [When it steps aside](#when-it-steps-aside)), or the file isn't in the folder the running game reads. Check that it's in the `mods\<version>\` folder that matches the version in `version.xml`, in the install you actually launch. Steam and Wargaming Game Center installs are separate folders.

**How do I make the map bigger or smaller?**
The same way as the game's own: its minimap size keys and setting. The enlarged (Ctrl) map has its own size slider in the Mod Menu.

**I don't want the map to grow when I hold Ctrl.**
Ctrl still frees the cursor as it always does; the map only grows while you hold it. Switch off "Enlarge the map with Ctrl" in the Mod Menu to keep it in its corner.

**The front lines say my team is ahead, but we lost that flank.**
They read the health on the map and each team's total, which is a good guide but not a prophecy. Switch them off in the Mod Menu or with the quick buttons if you would rather not have them.

**The enlarged map looks soft.**
Install the [HD maps](#hd-maps-optional). Maps added to the game after the pack was made fall back to the game's own picture until the pack is updated.

**It disappeared after I updated my mods.**
Aslain's Mod Manager empties the `mods` folder on every install. See [Using Aslain's Mod Manager?](#using-aslains-mod-manager).

**How do I turn it off without uninstalling?**
The Enabled switch at the top of the NextGen Minimap page in the Mod Menu.

---

## Credits and license

- NextGen Minimap is © VagueDustin. **All rights reserved**: no redistribution or reuse without permission.
- Tank names are set in Saira Condensed, Saira Extra Condensed or Fira Sans Extra Condensed, under the SIL Open Font License. The licence texts are packed in the mod beside the fonts.
- The map pictures in the optional HD maps pack are Wargaming's, upscaled. The rest of the mod and every picture on this page are my own work.
- *World of Tanks* is a trademark of Wargaming. This is an unofficial fan mod, not made, endorsed or supported by Wargaming.
- Also from me: [NextGen Battle Tracker](https://github.com/VagueDustin/wot-nextgen-battle-tracker), my animated team health panel, [NextGen Reticle](https://github.com/VagueDustin/wot-nextgen-reticle), my crosshair mod, and [Hollow Bell](https://github.com/VagueDustin/wot-hollow-bell) and [Sergeant Biscuit](https://github.com/VagueDustin/wot-sergeant-biscuit), two crew voices that react to your battle.

<div align="center"><sub>Provided by VagueDustin Enterprises™.</sub></div>
