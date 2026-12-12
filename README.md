<div align="center">

<img src="art/cover.jpg" alt="NextGen Reticle: a modern, animated crosshair for World of Tanks. A green aiming circle on a target shows a 72% chance to penetrate, 212 mm of armor against 258 mm of penetration, 3.4 seconds of reload left, and a gold 375 damage number above it." width="100%">

# NextGen Reticle for World of Tanks

**A modern, animated crosshair that puts everything that decides a shot on the aim point: reload, chance to penetrate, aim state, and how your damage rolled.**

<a href="https://github.com/VagueDustin/wot-nextgen-reticle/releases/download/v1.0.0/NextGenReticle-1.0.0-Setup.exe"><img src="art/badges/download.svg" alt="Download the Windows installer"></a>
<a href="https://github.com/VagueDustin/wot-nextgen-reticle/releases/download/v1.0.0/vaguedustin.nextgenreticle_1.0.0.wotmod"><img src="art/badges/download-wotmod.svg" alt="Download the .wotmod file for a manual install"></a>
<a href="https://github.com/VagueDustin/wot-nextgen-reticle/releases"><img src="art/badges/releases.svg" alt="All release files"></a>

Version 1.0.0 · World of Tanks 2.4.2.1 · three styles · settings in Aslain's Mod Menu · free

1.0.0 is the first official release. Found a problem? Tell me.

</div>

---

## Not another reskin

Most popular World of Tanks crosshairs come from the same idea, a decade old: the game's Flash crosshair with its files swapped out. They tend to be heavy on text and light on motion, and they can break when a patch touches those files.

NextGen Reticle (NGX for short) is built on the game's modern HTML interface, not Flash. It replaces no game files. The reticle is positioned by the game engine itself, the same way the game places its own marker, so it stays on your gun's aim point.

I come from first-person shooters, where the crosshair tells you everything without making you look away. That is the brief here: a clean reticle that carries its information in its own shape, colour and motion, with text kept short and close.

<img src="art/styles.webp" alt="The three styles, Halo, Bracket and Gauge, through one shot: the circle kicks and a gold 362 damage number pops, the reload sweeps back, the colour moves from green through amber to red as the target angles, and a pulse marks the shell being loaded." width="100%">

<div align="center"><sub>Every reticle on this page is drawn by the mod's own drawing code, over a blurred screenshot. They are not battle captures.</sub></div>

## Three styles

Pick one on the settings page. Halo is the default.

| Style | How it reads |
|---|---|
| **Halo** | The aiming circle is the reload meter. It empties when you fire and sweeps back clockwise. Four notches click in when you are fully aimed, and turn into an X while you reload. |
| **Bracket** | Four ticks, and the gap between them is your dispersion. They turn into an X while you reload and snap back to a plus when the shell is in. A short arc underneath carries the reload. |
| **Gauge** | The full instrument: a reload arc on the left, your own hit points on the right, distance above, and the circle dashed until you are fully aimed, with the seconds left to aim beside it. |

---

## New in 1.0.0

- **The Esc menu button is off by default.** If you want it, turn on "Button in the battle Esc menu" on the Style tab of the Mod Menu page. If you already had NGX, your own setting stays as it was.
- **The colour picker is free.** The preview in the Mod Menu now sits fully beside the picker.
- **Fixed:** without a Mod Menu, switching a setting back to its default in battle could leave the old value in place.

## New in 0.10.0

- **The Esc menu button sits under Back to Battle.** In 0.9.0 it covered Back to Battle in live battles. It now has its own place for live battles and for replays, the same at every resolution and interface scale.
- **Halo turns while you reload.** The four marks on its circle turn into an X and snap back to a plus when the shell is in, as Bracket's ticks do.
- **Five more camera aim marks:** cross and dot, circle, chevron, corners and T shape, beside cross, dot and off.
- **The shot line** (off by default). A line straight up from the camera aim point, like the one on the game's own crosshair: line it up with the hit indicator and fire back blind. Its length, distance, thickness and opacity are settings. It stays with your camera, never the gun.

## New in 0.9.0

- **Switch style key.** Bind a key on the NextGen Reticle page of the Mod Menu and each press in battle steps Halo, Bracket, Gauge and back to Halo. It does nothing while you type in chat.
- **A NextGen Reticle button in the Esc menu.** In battle it opens a small floating panel: style, size, readout, camera aim mark, shot feedback, and the damage number's switch, size and time. Changes apply live and are saved. The panel never takes your controls: it stays where you drag it while you play, and it takes clicks only while the game has the mouse out (hold Ctrl, or have the Esc menu open). Since 1.0.0 the button is off until you turn it on.
- **Damage numbers coloured by how the shot rolled**, with size and time settings. See [Every shot answers back](#every-shot-answers-back).
- **An update notice.** Once per game session, in the garage, NGX reads one small file from this page and shows a plain notice if a newer version is out. It never downloads or installs anything and sends nothing about you. The modpack build has no check.

---

## What it shows you

### Will it penetrate?

The reticle colours itself by the chance to penetrate the armor under your gun. The figure comes from the game's own shot check, the same one behind the stock penetration indicator, so it never disagrees with the game.

<img src="art/features/pencolour.jpg" alt="Four aiming circles: green for penetrates, amber for maybe, red for no penetration, purple for ricochet" width="100%">

Beside the reticle, while you are on a target: the chance in percent, and the armor in the way against your shell's penetration, in millimetres. Show either one, both or neither.

<img src="art/features/readout.jpg" alt="The readout beside the circle in its three forms: 72% chance, 212 / 258 mm armor, or both" width="100%">

### When can I fire?

- **Reload** is drawn into the reticle itself, with the seconds beside it to one or two decimals.
- **A pulse** marks the instant the shell is in.
- **Clip guns** get a pip for every shell left. Autoreloaders show the shell that is loading as it fills.
- **The seconds and the pips sit by the camera aim mark**, in the middle of your screen, so you can read them with your turret locked or turned away.

<img src="art/features/reload.jpg" alt="Where the reload seconds and the clip pips sit in Halo, Bracket and Gauge: 1.6 seconds left, two of four shells in the clip" width="100%">

### Am I aimed?

The circle is the true dispersion the game computes, with no minimum and no maximum, so what it covers is where the shell can go. A cue clicks in the moment you are fully aimed, and Gauge counts the seconds until then.

<img src="art/features/aimcue.jpg" alt="A large plain circle while aiming, and a small circle with four notches when fully aimed" width="70%">

### Where is my gun going?

The reticle sits where the shell will go. A small mark sits where your camera is aiming, which is where the gun will end up. While the turret turns they are apart; when the gun arrives they read as one crosshair. The mark dims while the gun is still travelling and pulses once when it gets there. Pick from seven designs or none, with an optional faint line between the two.

<img src="art/features/cammark.jpg" alt="The camera aim mark as a cross, a dot, or off, with the gun circle still travelling toward it" width="100%">

<img src="art/features/cammark-all.png" alt="The eight choices for the camera aim mark: cross, dot, off, cross and dot, circle, chevron, corners and T shape" width="70%">

### Where did that shot come from?

Turn on the shot line and a line rises from the camera aim point. Turn until it meets the game's hit indicator, and you are facing whoever shot you.

<img src="art/features/shotline.png" alt="The reticle without the shot line, and with it: a line rising straight up from the centre" width="50%">

---

## Every shot answers back

<img src="art/shots.webp" alt="One shot after another on Halo: a blue 225 for a low roll, a white 300 for an average roll, a gold 375 for a high roll, a kill with a double shock ring and an underlined number, a red NO PEN and a purple RICOCHET" width="70%">

**Shot feedback is part of the reticle.** On a penetration the circle kicks out and settles, a shock ring leaves it and its marks flash in the penetration colour. A kill does it harder, with a second ring. NO PEN and RICOCHET get quieter versions and a word, so a bounce never looks like a hit. If you prefer a plain hit marker, switch to Classic.

**The damage number is the game's own figure for your shot**, right above the circle, big enough to catch without looking for it.

**It is coloured by how the shot rolled.** A shell's damage lands anywhere from 25% under to 25% over its average. NGX knows which shell you fired, so it shades the number from blue at the low end, through white, to gold at the high end.

<img src="art/features/roll.jpg" alt="225 in blue for a low roll, 300 in white for an average roll, 375 in gold for a high roll" width="100%">

- One shell through two tanks shows the total and the count.
- On a fast autoloader, earlier numbers step up and dim, four at most, so nothing gets covered.
- The number never sits on the aim point or the readout.
- Size and time on screen are both settings.

The roll colour only appears when the figure really is a plain roll. A kill, splash, a high-explosive shell that did not penetrate, and tanks or shots with a special damage mechanic get the number in neutral. So does every battle type outside random, ranked, Mapbox and training rooms, where vehicles may not be fighting with their normal numbers.

---

## Settings

NGX adds one page to **Aslain's Mod Menu** (it comes with Aslain's modpack). The settings and the Switch style key need a Mod Menu. The reticle itself works without one, on its defaults.

- **A live preview.** The real reticle is drawn in the garage while the page is open. Change a setting and it plays a short demo of exactly what that setting affects.
- **Pictures in the tooltips.** Hover the info icon beside a setting to see what each choice looks like.

| Tab | What you can change |
|---|---|
| **Style** | Halo, Bracket or Gauge. Switch style key. Size from 50 to 200%, line weight, opacity, and a dark edge that keeps the reticle readable against bright sky. The camera aim mark (eight choices), the line to the gun while it turns, the shot line with its length, distance, thickness and opacity, and the button in the Esc menu (off by default). |
| **Readouts** | Colour by penetration. The readout: chance, armor, both or nothing. Reload seconds and their decimals. The fully aimed cue and the seconds to aim. Gauge's hit points arc and distance. |
| **Colours** | Neutral, penetrates, maybe, no penetration, ricochet, low damage roll, high damage roll. Colours you have not changed follow the game's colour-blind setting. |
| **Motion** | Full or reduced motion. The ready pulse. Shot feedback: animated, classic or off. The damage number, its size (50 to 300%), how long it stays (1 to 5 seconds), and the roll colour. |

Size scales the text and the furniture, never the circle: the circle is always the true dispersion.

<img src="art/features/edge.jpg" alt="The reticle over a bright sky with the dark edge on, where it stays readable, and off, where it washes out" width="70%">

The switch at the top of the page turns the whole mod off and gives you the game's own crosshair back.

---

## Install

**The installer (one click).**

1. Close the game.
2. Download [`NextGenReticle-1.0.0-Setup.exe`](https://github.com/VagueDustin/wot-nextgen-reticle/releases/download/v1.0.0/NextGenReticle-1.0.0-Setup.exe) and run it.
3. It finds your game, removes older copies of the mod, and, when Aslain's modpack is installed, also copies the mod into Aslain's `Aslain_custom_mods` folder so a clean install does not wipe it.

The installer is unsigned, so Windows SmartScreen asks once: click "More info", then "Run anyway".

**Or by hand.**

1. Close the game.
2. Download [`vaguedustin.nextgenreticle_1.0.0.wotmod`](https://github.com/VagueDustin/wot-nextgen-reticle/releases/download/v1.0.0/vaguedustin.nextgenreticle_1.0.0.wotmod).
3. Find your game folder:
   - **Steam:** `C:\Program Files (x86)\Steam\steamapps\common\World of Tanks\na` (or `eu`, `asia`)
   - **Wargaming Game Center:** usually `C:\Games\World_of_Tanks_NA` (or `_EU`, `_ASIA`)
4. Copy the file into `mods\<game version>\`, for example `mods\2.4.2.1\`. Use the highest-numbered folder; older ones are leftovers from earlier patches.
5. Delete any older `vaguedustin.nextgenreticle_*` file from that folder, so two versions don't load together.
6. Remove any other mod that replaces the crosshair (see [Compatibility](#compatibility)).
7. Start the game.

```
World of Tanks\na\
  mods\
    2.4.2.1\
      vaguedustin.nextgenreticle_1.0.0.wotmod
```

> [!IMPORTANT]
> Every game patch changes the version folder. After a patch, move the file into the new `mods\<version>\` folder, or run the installer again.

### Using Aslain's Mod Manager?

Aslain's Mod Manager does a clean install by default: every time you update or change your mods, it empties the `mods` folder first, which removes any mod it didn't install itself, NGX included. The installer already handles this by copying the mod into `Aslain_custom_mods`.

For a manual install, copy the same `.wotmod` file into `Aslain_custom_mods\mods\version\` in your game folder as well (the folder is really named `version`). The manager puts everything in that folder back at the end of each install.

### Uninstall

Delete the `vaguedustin.nextgenreticle_*.wotmod` file from `mods\<version>\` (and from `Aslain_custom_mods\mods\version\` if you put it there). The game's own crosshair comes straight back. Nothing else was changed.

---

## When it steps aside

A wrong crosshair is worse than the stock one, so NGX hands the game's own crosshair back rather than guess.

- **Artillery.** There is no artillery support: on an SPG NGX stands down for the whole battle, and that is deliberate.
- **Tanks whose gun adds its own parts to the crosshair** (double-barrelled guns, charged shots and similar). The stock crosshair stays for that battle.
- **Whenever the game's crosshair would be hidden anyway:** the interface is off, you are in a view other than arcade or sniper, you are dead, or you are watching another tank.
- **If something it depends on has changed**, after a game update or because of another mod, it stands down for the battle and leaves one line in the game's log saying why.

## Fair play

NGX shows you your own gun, your own tank, and what the game's own shot check already works out for the spot under your gun. Nothing else.

- No lead calculation and no aim assistance.
- No enemy reload timers.
- No enemy aim points.
- No changes to the armor overlay (the Armor Flashlight).
- No telemetry. The only network access is the update notice described above, which reads one small file and sends nothing about you.

It replaces no game files, and it never writes to your saved game settings.

---

## Compatibility

- **Game version:** World of Tanks 2.4.2.1 (NA client tested). Other regions and Lesta are not tested.
- **Other crosshair mods:** it cannot run alongside a mod that replaces the crosshair itself (the classic Flash crosshair packs). Remove those first.
- **Mods that add to the battle interface without replacing the crosshair** are fine. Its shot feedback is built to work on top of another mod's hook (such as In-Battle Statistics); I have not verified that in game.
- **Mod Menu:** optional for the reticle, needed for the settings page, its preview, its tooltip pictures and the Switch style key. Aslain's Mod Menu is the one I build for.
- **Needs nothing else.** No other mod or library has to be installed.

## FAQ

**I still see the game's crosshair.**
Either you are in a tank it steps aside for (see [When it steps aside](#when-it-steps-aside)), or the file isn't in the folder the running game reads. Check that it's in the highest `mods\<version>\` folder of the install you actually launch. Steam and Wargaming Game Center installs are separate folders.

**The circle is smaller than the game's.**
That is on purpose. The game stops shrinking its circle at a minimum size; NGX always draws the true dispersion.

**The damage number is white.**
The colour only appears when the figure is a plain roll of the shell you fired: not on a kill, splash or a shell with a special damage mechanic, and only in random, ranked, Mapbox and training battles. On a fast gun the colour arrives about half a second after the number, once the mod is sure which shot it belongs to.

**Why are the reload seconds in the middle of the screen and not on the circle?**
So you can read them while your turret is locked or still turning. Once the gun arrives, the two are in the same place.

**It disappeared after I updated my mods.**
Aslain's Mod Manager empties the `mods` folder on every install. See [Using Aslain's Mod Manager?](#using-aslains-mod-manager).

**How do I turn it off without uninstalling?**
The switch at the top of the NextGen Reticle page in the Mod Menu.

---

## Credits and license

- NextGen Reticle is © VagueDustin. **All rights reserved**: no redistribution or reuse without permission.
- *World of Tanks* is a trademark of Wargaming. This is an unofficial fan mod, not made, endorsed or supported by Wargaming.
- Also from me: [Hollow Bell](https://github.com/VagueDustin/wot-hollow-bell) and [Sergeant Biscuit](https://github.com/VagueDustin/wot-sergeant-biscuit), two crew voices that react to your battle.

<div align="center"><sub>Provided by VagueDustin Enterprises™.</sub></div>
