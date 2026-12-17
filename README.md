<div align="center">

<img src="art/cover.png" alt="NextGen Reticle: a modern, animated crosshair for World of Tanks. A green aiming circle on a tank shows a 72% chance to penetrate, 212 mm of armor against 258 mm of penetration, 4.6 seconds of reload left, and a gold 375 damage number above it." width="100%">

# NextGen Reticle for World of Tanks

**A modern, animated crosshair that puts everything that decides a shot where you are already looking: the reload, the chance to penetrate, whether you are fully aimed, and how well your damage rolled.**

<a href="https://github.com/VagueDustin/wot-nextgen-reticle/releases/download/v1.3.1/NextGenReticle-1.3.1-Setup.exe"><img src="art/badges/download.svg" alt="Download the Windows installer"></a>
<a href="https://github.com/VagueDustin/wot-nextgen-reticle/releases/download/v1.3.1/vaguedustin.nextgenreticle_1.3.1.wotmod"><img src="art/badges/download-wotmod.svg" alt="Download the .wotmod file for a manual install"></a>
<a href="https://github.com/VagueDustin/wot-nextgen-reticle/releases"><img src="art/badges/releases.svg" alt="All release files"></a>

Version 1.3.1 · World of Tanks 2.4.2.2 · settings in Aslain's Mod Menu · free

Found a problem? Tell me.

</div>

---

## The crosshair, rebuilt

Most popular World of Tanks crosshairs come from the same idea, a decade old: the game's Flash crosshair with its files swapped out. They tend to be heavy on text and light on motion, and they can break when a patch touches those files.

NextGen Reticle (NGX for short) takes the crosshair's place instead. It is built on the game's modern HTML interface, not Flash, and it replaces no game files. The circle is the reload meter. Its colour is your chance to penetrate. Its size is the true dispersion. It kicks when you hit, and the damage number comes up in the colour of its roll. I come from first-person shooters, where the crosshair tells you everything without making you look away, and that is the brief here.

<img src="art/hero.webp" alt="The aim travels over one tank: red on the gun mantlet, green on the side, where a shot lands for a gold 375, then purple on the turret roof while the circle sweeps back as the gun reloads." width="100%">

<table>
<tr>
<td width="50%"><img src="art/halo.jpg" alt="Halo, loaded and fully aimed at a tank's side: a green circle with four notches, 72%, 212 against 258 mm." width="100%"></td>
<td width="50%"><img src="art/bracket.jpg" alt="Bracket while reloading: four amber ticks turned into an X, 50%, and a short reload arc underneath with 3.5 seconds left." width="100%"></td>
</tr>
<tr>
<td width="50%"><img src="art/gauge.jpg" alt="Gauge on a gun mantlet: a dashed red circle, 4%, with a reload arc on the left, hit points on the right and the distance above." width="100%"></td>
<td width="50%"><img src="art/kill.jpg" alt="A kill on Halo: two shock rings leave the circle and an underlined 318 stands above it." width="100%"></td>
</tr>
</table>

It is also one mod instead of a whole stack. True circle size, penetration colours, armor and pen chance, reload timer, aim timer, damage numbers, a faster reticle: players collect these one mod at a time. NGX builds them all into one crosshair.

## New in 1.3

- **1.3.1:** updated for World of Tanks 2.4.2.2.
- **Faster aim updates is smooth now, and on by default.** The turret on your screen, the circle and the aim the server gets all move every frame, where the game moves them about ten times a second. I tuned it in my own live battles, the last two on the Strv 103-0 and the TVP T 50/51.
- **The circle sits exactly where the gun points.** It is drawn right after the gun moves each frame, on the game's own marker. Before, it could trail a frame behind and show as two or more circles while you moved the mouse.
- **Siege mode tanks with a fixed gun** (Strv 103B, Strv 103-0, Strv S1, UDES 03 and others): the circle no longer moves in steps while the hull turns or drives.
- **The installer picks the right folder.** It now installs into the mods folder for the version your game is on, not the highest-numbered one. Some tools create the next version's folder early, and the mod then landed where the game did not look.

> [!NOTE]
> If you already set up NGX 1.1.0 or later with a Mod Menu, your saved setting stays as it was, so turn on "Faster aim updates" at the Style tab. You can turn it off there too, and the reticle then works as before. If you still see the circle double or stutter, tell me your tank.

<details>
<summary>Earlier versions</summary>

#### New in 1.2.1

**Faster aim updates works a new way.** In 1.2.0 the circle still stuttered in my own battle. NGX was working out where the gun points next to the game's own calculation. Now it runs the game's real gun every frame instead, so the turret on your screen, the circle and the aim the server gets all move together.

If you also run Responsive Reticle, NGX leaves the gun to it. The circle could still show double in this version, and it moved in steps on siege mode tanks with a fixed gun: see 1.3.0.

#### New in 1.2.0

**Faster aim updates, rebuilt.** Off by default in this version. With it on:

- **The server gets your aim point every frame**, where the game sends it up to ten times a second, so your gun can start turning sooner. The server still decides how fast it turns and how it aims.
- **Firing no longer holds the gun.** The game keeps the gun on your last shot for 0.12 to 0.2 seconds after you fire. NGX lets it follow you right away.

It is not used with the server reticle or in replays. The circle could still stutter in this version: see 1.3.0.

#### New in 1.1.0

- **Special guns get their own reticle.** Twin guns like the FV226 Contradictious, the dual guns, and 25 more gun mechanics, from the Victorious's Combat Throttle to the Object 432U's heat shot, siege mode and the autoloader boost. Each has its own animation. See [Special guns](#special-guns). With these, artillery is the only class NGX hands back to the game.
- **The battle panel opens with a key.** The Esc menu button is gone: it bugged out too often. Press **O** in battle to show or hide the panel, and hold Ctrl to use the mouse on it. You can change the key on the Style tab of the Mod Menu page.
- **Faster aim updates, experimental.** A new setting on the Style tab moves the circle every frame instead of about ten times a second. It was off by default then. Rebuilt since: see 1.3.0.
- **Fixed:** in modes where your tank respawns or upgrades in place, NGX now checks the new tank and gun again.

#### New in 1.0.0

- **The Esc menu button is off by default.** If you want it, turn on "Button in the battle Esc menu" on the Style tab of the Mod Menu page. If you already had NGX, your own setting stays as it was.
- **The colour picker is free.** The preview in the Mod Menu now sits fully beside the picker.
- **Fixed:** without a Mod Menu, switching a setting back to its default in battle could leave the old value in place.

#### New in 0.10.0

- **The Esc menu button sits under Back to Battle.** In 0.9.0 it covered Back to Battle in live battles. It now has its own place for live battles and for replays, the same at every resolution and interface scale.
- **Halo turns while you reload.** The four marks on its circle turn into an X and snap back to a plus when the shell is in, as Bracket's ticks do.
- **Five more camera aim marks:** cross and dot, circle, chevron, corners and T shape, beside cross, dot and off.
- **The shot line** (off by default). A line straight up from the camera aim point, like the one on the game's own crosshair: line it up with the hit indicator and fire back blind. Its length, distance, thickness and opacity are settings. It stays with your camera, never the gun.

#### New in 0.9.0

- **Switch style key.** Bind a key on the NextGen Reticle page of the Mod Menu and each press in battle steps Halo, Bracket, Gauge and back to Halo. It does nothing while you type in chat.
- **A NextGen Reticle button in the Esc menu.** In battle it opens a small floating panel: style, size, readout, camera aim mark, shot feedback, and the damage number's switch, size and time. Changes apply live and are saved. The panel never takes your controls: it stays where you drag it while you play, and it takes clicks only while the game has the mouse out (hold Ctrl, or have the Esc menu open). Since 1.0.0 the button is off until you turn it on, and since 1.1.0 the O key opens the panel instead.
- **Damage numbers coloured by how the shot rolled**, with size and time settings. See [Every shot answers back](#every-shot-answers-back).
- **An update notice.** Once per game session, in the garage, NGX reads one small file from this page and shows a plain notice if a newer version is out. See [Updates](#updates).

</details>

---

## What it shows

### Three styles

<img src="art/styles.webp" alt="The three styles, Halo, Bracket and Gauge, through one shot: the circle kicks and a gold 362 damage number pops, the reload sweeps back, the colour moves from green through amber to red as the target angles, and a pulse marks the shell being loaded." width="100%">

- **Halo**, the default. The aiming circle is the reload meter. It empties when you fire and sweeps back clockwise. Four notches click in when you are fully aimed, and turn into an X while you reload.
- **Bracket.** Four ticks, and the gap between them is your dispersion. They turn into an X while you reload and snap back to a plus when the shell is in. A short arc underneath carries the reload.
- **Gauge**, the full instrument. A reload arc on the left, your own hit points on the right, distance above, and the circle dashed until you are fully aimed, with the seconds left to aim beside it.

### Will it penetrate?

<img src="art/features/pencolour.jpg" alt="Four aiming circles: green for penetrates, amber for maybe, red for no penetration, purple for ricochet" width="100%">

The reticle colours itself by the chance to penetrate the armor under your gun. The figure comes from the game's own shot check, the same one behind the stock penetration indicator, so it never disagrees with the game.

<img src="art/features/readout.jpg" alt="The readout beside the circle in its three forms: 72% chance, 212 / 258 mm armor, or both" width="100%">

Beside the reticle, while you are on a target: the chance in percent, and the armor in the way against your shell's penetration, in millimetres. Show either one, both or neither.

### When can I fire?

<img src="art/features/reload.jpg" alt="Where the reload seconds and the clip pips sit in Halo, Bracket and Gauge: 1.6 seconds left, two of four shells in the clip" width="100%">

- **Reload** is drawn into the reticle itself, with the seconds beside it to one or two decimals.
- **A pulse** marks the instant the shell is in.
- **Clip guns** get a pip for every shell left. Autoreloaders show the shell that is loading as it fills.
- **The seconds and the pips sit by the camera aim mark**, in the middle of your screen, so you can read them with your turret locked or turned away.

### Am I aimed?

<img src="art/features/aimcue.jpg" alt="A large plain circle while aiming, and a small circle with four notches when fully aimed" width="100%">

The circle is the true dispersion the game computes, with no minimum and no maximum, so what it covers is where the shell can go. A cue clicks in the moment you are fully aimed, and Gauge counts the seconds until then.

### Where is my gun going?

<img src="art/features/cammark.jpg" alt="The camera aim mark as a cross, a dot, or off, with the gun circle still travelling toward it" width="100%">

The reticle sits where the shell will go. A small mark sits where your camera is aiming, which is where the gun will end up. While the turret turns they are apart; when the gun arrives they read as one crosshair. The mark dims while the gun is still travelling and pulses once when it gets there. Pick from seven designs or none, with an optional faint line between the two.

<img src="art/features/cammark-all.png" alt="The eight choices for the camera aim mark: cross, dot, off, cross and dot, circle, chevron, corners and T shape" width="70%">

### Where did that shot come from?

Turn on the shot line and a line rises from the camera aim point. Turn until it meets the game's hit indicator, and you are facing whoever shot you.

<img src="art/features/shotline.png" alt="The reticle without the shot line, and with it: a line rising straight up from the centre" width="50%">

### Every shot answers back

<img src="art/shots.webp" alt="One shot after another on Halo: a blue 225 for a low roll, a white 300 for an average roll, a gold 375 for a high roll, a kill with a double shock ring and an underlined number, a red NO PEN and a purple RICOCHET" width="100%">

- **Shot feedback is part of the reticle.** On a penetration the circle kicks out and settles, a shock ring leaves it and its marks flash in the penetration colour. A kill does it harder, with a second ring.
- **NO PEN and RICOCHET** get quieter versions and a word, so a bounce never looks like a hit. If you prefer a plain hit marker, switch to Classic.
- **The damage number is the game's own figure for your shot**, right above the circle, big enough to catch without looking for it. It never sits on the aim point or the readout.
- **One shell through two tanks** shows the total and the count.
- **On a fast autoloader**, earlier numbers step up and dim, four at most, so nothing gets covered.

<img src="art/features/roll.jpg" alt="225 in blue for a low roll, 300 in white for an average roll, 375 in gold for a high roll" width="100%">

**The number is coloured by how the shot rolled.** A shell's damage lands anywhere from 25% under to 25% over its average. NGX knows which shell you fired, so it shades the number from blue at the low end, through white, to gold at the high end.

The roll colour only appears when the figure really is a plain roll. A kill, splash, a high-explosive shell that did not penetrate, and tanks or shots with a special damage mechanic get the number in neutral. So does every battle type outside random, ranked, Mapbox and training rooms, where vehicles may not be fighting with their normal numbers.

---

## Special guns

Many newer tanks have a gun that works differently: two barrels, a shot you charge, a gun that heats up, an ability on a key. The game adds its own parts to its crosshair for these. NGX draws each one itself, in the reticle's own shape language: a crown over the ring, a band, pips and marks that fill, flash and lift away, in the same colours and motion as everything else. They show only your own tank's state, from what the game already tells you.

<table>
<tr><td width="33%" valign="top"><img src="art/mechanics/twin_gun.webp" alt="FV226 Contradictious twin gun: the round reticle stretches into a wide salvo shape with a times two reload, then shrinks back to a circle for single shots" width="100%"><br><b>Twin gun</b><br><sub>Two barrel marks. The one that fires next is lit, and a salvo bridges them.<br><i>FV226 Contradictious, FV225 Collector, FV224 Chopper, FV230 Canopener, FV229 Contender, FV4025 Contriver, FV227 Conceiver</i></sub></td><td width="33%" valign="top"><img src="art/mechanics/dual_gun.webp" alt="IS-3-II dual gun: a single shot empties one of the two barrel arcs, then a held charge turns the arcs amber and red as the salvo fires" width="100%"><br><b>Dual gun</b><br><sub>Each barrel has its own half of the band. Hold fire and both sweep in to the salvo.<br><i>IS-3-II, IS-2-II, ST-II, Object 703 II, Object 265 II, E 65 Zwilling, Black Prince II, Yong Bing and the other dual-gun tanks</i></sub></td><td width="33%" valign="top"><img src="art/mechanics/dual_accuracy.webp" alt="Type 71 dual accuracy: the shot widens the circle to its heated size, then the crown lights green when the gun is cool and the circle tightens again" width="100%"><br><b>Dual accuracy</b><br><sub>The crown lights when the gun is cool, and marks show how wide it opens once hot.<br><i>Type 71, Type 68, Type 57, Type 63, Kame, Ashigaru, Headshaker and one more</i></sub></td></tr>
<tr><td width="33%" valign="top"><img src="art/mechanics/charge_shot.webp" alt="Object 432U heat shot: segments over the ring heat up while the bonus climbs to plus 18 percent, then the heated shot fires and the reload starts" width="100%"><br><b>Heat shot</b><br><sub>Three segments heat up. Hold too long and a red fuse burns toward the lock.<br><i>Object 432U</i></sub></td><td width="33%" valign="top"><img src="art/mechanics/chargeable_burst.webp" alt="Black Rock chargeable burst: penetrating hits fill the burst arcs until the reload reads times two, then the burst fires and the arcs empty" width="100%"><br><b>Chargeable burst</b><br><sub>Penetrations arm the burst, then it fires in one go.<br><i>Black Rock</i></sub></td><td width="33%" valign="top"><img src="art/mechanics/low_charge_shot.webp" alt="Gorilla quick shot: during the reload an amber QUICK window opens over the ring, the last two seconds show a red LOCK, and then a quick shot is fired" width="100%"><br><b>Quick shot</b><br><sub>The reload band shows the quick shot window and the lock before the full charge.<br><i>Gorilla</i></sub></td></tr>
<tr><td width="33%" valign="top"><img src="art/mechanics/battle_fury.webp" alt="T803 battle fury: a hit raises the fury arcs from level 2 to 3, a kill fills them to level 5, then the timer runs out and they fade" width="100%"><br><b>Battle fury</b><br><sub>Hits and kills stack segments, and a timer line shows how long the boost lasts.<br><i>T803</i></sub></td><td width="33%" valign="top"><img src="art/mechanics/stance_dance.webp" alt="CS-67 Szakal Engagement and Turbo: the lit half of the twin arc moves from Engagement to Turbo, then the Engagement ability shows ready, fired and running" width="100%"><br><b>Engagement and Turbo</b><br><sub>Two bars for the two stances, and the stance ability when it is ready.<br><i>CS-67 Szakal</i></sub></td><td width="33%" valign="top"><img src="art/mechanics/accuracy_stacks.webp" alt="Leopard 120 V accuracy stacks: standing still fills the stack segments one by one up to full calibration, and firing spends them all" width="100%"><br><b>Accuracy stacks</b><br><sub>Levels build while you hold still and close into one arc at full calibration.<br><i>Leopard 120 V</i></sub></td></tr>
<tr><td width="33%" valign="top"><img src="art/mechanics/overheat_stacks.webp" alt="Hirschkaefer preheat: after a short delay an amber arc heats up over the ring and the damage climbs from 310, then firing spends the preheat" width="100%"><br><b>Preheat</b><br><sub>Stopped, the band heats up and the damage bonus counts up beneath the ring.<br><i>Hirschkäfer</i></sub></td><td width="33%" valign="top"><img src="art/mechanics/heating_zones.webp" alt="STK-2 heat zones gun: a shot from a cold gun heats the arc into amber, a second shot pushes it into the red top zone, then it cools back down" width="100%"><br><b>Heat zones</b><br><sub>A thermometer crown: white in the comfort zone, red at the top.<br><i>STK-2</i></sub></td><td width="33%" valign="top"><img src="art/mechanics/shell_calibration.webp" alt="Vz. 63P shell calibration: a penetration arms a damage bonus, a bounce arms a penetration bonus, the bonus shell fires, and a miss gives no bonus" width="100%"><br><b>Shell calibration</b><br><sub>A penetration arms more damage, a bounce arms more penetration.<br><i>Vz. 63P</i></sub></td></tr>
<tr><td width="33%" valign="top"><img src="art/mechanics/pillbox_siege.webp" alt="Strv 107-12 Pillbox mode: holding the siege key fills an amber arc from Travel to Pillbox, then Pillbox goes to Siege and a tap returns to Travel" width="100%"><br><b>Pillbox mode</b><br><sub>A two-step ladder from travel to siege to pillbox.<br><i>Strv 107-12</i></sub></td><td width="33%" valign="top"><img src="art/mechanics/stationary_reload.webp" alt="AS-XX 40 t stationary reload: the shell pips refill one by one while the tank stands still, then the reload key cuts the sequence short" width="100%"><br><b>Stationary reload</b><br><sub>The gun locks, then the clip refills shell by shell.<br><i>AS-XX 40 t</i></sub></td><td width="33%" valign="top"><img src="art/mechanics/propellant_gun.webp" alt="Fauteur propellant afterburner: the charge arc fills to the limiter mark, overcharges in amber past it, and firing spends the charge" width="100%"><br><b>Propellant afterburner</b><br><sub>Charge up to the limiter, then overcharge past it in amber.<br><i>Fauteur</i></sub></td></tr>
<tr><td width="33%" valign="top"><img src="art/mechanics/rocket_launcher.webp" alt="Ho-Ri Shugo rocket launcher: the rocket arc empties at launch, refills over the reload and shows loaded again" width="100%"><br><b>Rocket launcher</b><br><sub>A chevron for rocket aim mode, then the launch and the reload.<br><i>Ho-Ri Shugo</i></sub></td><td width="33%" valign="top"><img src="art/mechanics/autoreloader_surge.webp" alt="CAV mod. 71 surge charges: a charge builds and is stored in the arcs, then switching it on turns them amber and spends them shell by shell" width="100%"><br><b>Surge charges</b><br><sub>Charges build and store, then each one speeds up a shell.<br><i>CAV mod. 71</i></sub></td><td width="33%" valign="top"><img src="art/mechanics/combat_throttle.webp" alt="FV4602 Victorious Combat Throttle: switching it on shows an up chevron and a throttle countdown, then the cooldown runs in amber back to ready" width="100%"><br><b>Combat Throttle</b><br><sub>The crown fills as it deploys, drains while it runs, then cools down.<br><i>FV4602 Victorious</i></sub></td></tr>
<tr><td width="33%" valign="top"><img src="art/mechanics/concentration_mode.webp" alt="XM69 Hacker Gyro-Stabilizer: switched on, the ring thickens and counts down from 10, then it runs out into a 40 second amber cooldown" width="100%"><br><b>Gyro-Stabilizer</b><br><sub>Four ticks snap onto the ring while the stabilizer runs.<br><i>XM69 Hacker</i></sub></td><td width="33%" valign="top"><img src="art/mechanics/overheat_gun.webp" alt="Ares thermal overheat autocannon: holding fire heats the arc toward the warning mark, it turns amber, and then red when the gun overheats and locks" width="100%"><br><b>Overheat autocannon</b><br><sub>A thermometer that climbs while you hold fire, amber past the warning mark.<br><i>Ares 75, Ares 85, Ares 90 and the other Ares tanks</i></sub></td><td width="33%" valign="top"><img src="art/mechanics/extra_shot_clip.webp" alt="AMX 67 Imbattable extra shot cassette: the reload starts with one shell left, that shell is fired during the reload, and the reload runs through the extra time" width="100%"><br><b>Extra shot cassette</b><br><sub>The last shell stays ready while the cassette reloads.<br><i>AMX 67 Imbattable</i></sub></td></tr>
<tr><td width="33%" valign="top"><img src="art/mechanics/siege_mode.webp" alt="Strv 103B and CS-63 siege mode: an amber arc and suspension marks show the 103B going into and out of siege, then the CS-63 turbine switching on and off" width="100%"><br><b>Siege mode</b><br><sub>Feet plant under the ring as the tank goes into siege, or the turbine spins up.<br><i>Strv 103B, Strv 103-0, Strv S1, UDES 03, CS-63, Huggorm, Kunze Panzer and the other siege-mode tanks</i></sub></td><td width="33%" valign="top"><img src="art/mechanics/autoloader_boost.webp" alt="Autoloader boost: a ring fills around the next shell pip as the boost charges, shows charged, and the charged shell loads" width="100%"><br><b>Autoloader boost</b><br><sub>A ring charges around the loading shell, and breaks if you fire too soon.<br><i>Progetto C50 mod. 66, Progetto CC55 mod. 54, Progetto C45 mod. 71, Rinoceronte, Toro, Bélier, Scarabée</i></sub></td><td width="33%" valign="top"><img src="art/mechanics/power_mode.webp" alt="FV230 Breaker Direct Drive: an amber arc builds over the ring and turns red orange when Direct Drive switches on" width="100%"><br><b>Direct Drive</b><br><sub>The cell fills as you drive, then the drive ramps up in orange.<br><i>FV230 Breaker</i></sub></td></tr>
<tr><td width="33%" valign="top"><img src="art/mechanics/target_designator.webp" alt="leKpz Borkenkafer Laser Target Designator: the cooldown finishes, a diamond marker arms over the ring, and the next shot marks the target with an LTD countdown" width="100%"><br><b>Laser Target Designator</b><br><sub>It deploys, arms, and the laser mark drops onto the next shot.<br><i>leKpz Borkenkäfer</i></sub></td><td width="33%" valign="top"><img src="art/mechanics/support_weapon.webp" alt="Taschenratte support weapon: the two shell bars over the ring fire shell by shell, go straight into an amber 40 second reload, and show loaded again" width="100%"><br><b>Support weapon</b><br><sub>Two pips for the support shells, fired one by one, with their own reload.<br><i>Taschenratte</i></sub></td></tr>
</table>

<sub>Every clip is shown on Halo. Bracket and Gauge draw them too.</sub>

---

## Settings

A page in [Aslain's Mod Menu](https://github.com/Aslain/modmenu/releases/latest), under NextGen Reticle. The real reticle is drawn in the garage while the page is open: change a setting and it plays a short demo of exactly what that setting affects, and the info icon beside a setting shows what each choice looks like. Everything but the main switch applies at once, also in the middle of a battle. Without a Mod Menu the crosshair still works, with the defaults below.

| Setting | Default | What it does |
| --- | --- | --- |
| Enabled | on | The whole mod. Off: the game's own crosshair. Switching it back on takes effect from the next battle. |
| Style | Halo | Halo, Bracket or Gauge. |
| Switch style key | not set | Each press in battle steps to the next style. It does nothing while you type in chat. |
| Size | 100% | 50% to 200%. The text and the markings, never the circle: that is always the true dispersion. |
| Line weight | 100% | 50% to 200%. |
| Opacity | 100% | 30% to 100%. |
| Dark edge | on | A dark outline under every line and text, so it reads on any background. |
| Camera aim mark | cross | Cross, dot, cross and dot, circle, chevron, corners, T shape, or off. |
| Line to the gun while it turns | off | A faint line from the camera aim mark to the circle. |
| Faster aim updates | on | The gun and the circle move every frame. Not used with the server reticle or in replays. |
| Shot line | off | With its own length, distance, thickness and opacity. |
| Battle panel key | O | Shows or hides the battle panel. |
| Colour by penetration | on | Off: the reticle stays neutral. |
| Readout | both | Chance, armor, both or nothing. |
| Reload seconds | on, 1 decimal | One or two decimals. |
| Fully aimed cue | on | The mark that clicks in when you are fully aimed. |
| Seconds to aim, hit points arc, distance | on | Gauge only. |
| Seven colours | see below | Neutral, penetrates, maybe, no penetration, ricochet, low and high damage roll. |
| Motion | full | Reduced keeps the crosshair still: no turning, no pulse, no moving text. |
| Ready pulse | on | The ring that flashes out when the shell is in. |
| Shot feedback | animated | Or classic, a small hit marker, or off. |
| Damage number | on | 50% to 300% in size, 1 to 5 seconds on screen (2.5 at first). |
| Colour the damage roll | on | Off: every number is neutral. |

### The battle panel

Press **O** in battle for a small floating panel with the settings you change most: style, size, readout, camera aim mark, shot feedback, and the damage number's switch, size and time. Changes apply live and are saved. The panel never takes your controls: it stays where you drag it while you play, and it takes clicks only while the game has the mouse out, so hold Ctrl to use it.

### Colours

Every colour has its own picker. The ones you have not changed follow the game's colour-blind setting: turn that on in the game and the reticle switches to a set of colours picked to be told apart with it.

### Readable on any background

<img src="art/features/edge.jpg" alt="The reticle over a bright sky with the dark edge on, where it stays readable, and off, where it washes out" width="100%">

---

## Install

**The installer (one click).**

1. Close the game.
2. Download [`NextGenReticle-1.3.1-Setup.exe`](https://github.com/VagueDustin/wot-nextgen-reticle/releases/download/v1.3.1/NextGenReticle-1.3.1-Setup.exe) and run it.
3. It finds your game, removes older copies of the mod, and, when Aslain's modpack is installed, also copies the mod into Aslain's `Aslain_custom_mods` folder so a clean install does not wipe it.

The installer is unsigned, so Windows SmartScreen asks once: click "More info", then "Run anyway".

**Or by hand.**

1. Close the game.
2. Download [`vaguedustin.nextgenreticle_1.3.1.wotmod`](https://github.com/VagueDustin/wot-nextgen-reticle/releases/download/v1.3.1/vaguedustin.nextgenreticle_1.3.1.wotmod).
3. Find your game folder:
   - **Steam:** `C:\Program Files (x86)\Steam\steamapps\common\World of Tanks\na` (or `eu`, `asia`)
   - **Wargaming Game Center:** usually `C:\Games\World_of_Tanks_NA` (or `_EU`, `_ASIA`)
4. Copy the file into `mods\<game version>\`, for example `mods\2.4.2.2\`. Use the folder that matches your game's version, even if there's a higher-numbered one. To check the version, open `version.xml`, next to the `mods` folder, and look for the line like `v.2.4.2.2`. If that folder isn't there, create it.
5. Delete any older `vaguedustin.nextgenreticle_*` file from that folder, so two versions don't load together.
6. Remove any other mod that replaces the crosshair (see [Compatibility](#compatibility)).
7. Start the game.

```
World of Tanks\na\
  mods\
    2.4.2.2\
      vaguedustin.nextgenreticle_1.3.1.wotmod
```

> [!IMPORTANT]
> Every game patch changes the version folder. After a patch, move the file into the new `mods\<version>\` folder, or run the installer again.

### Using Aslain's Mod Manager?

Aslain's Mod Manager does a clean install by default: every time you update or change your mods, it empties the `mods` folder first, which removes any mod it didn't install itself, NGX included. The installer already handles this by copying the mod into `Aslain_custom_mods`.

For a manual install, copy the same `.wotmod` file into `Aslain_custom_mods\mods\version\` in your game folder as well (the folder is really named `version`). The manager puts everything in that folder back at the end of each install.

### Updates

Once per game session, in the garage, the mod reads one small file from this page to see whether a newer version is out. If there is one, you get a single plain notice. It never downloads or installs anything by itself, and it sends nothing about you. The modpack build has no check.

### Uninstall

Delete the `vaguedustin.nextgenreticle_*.wotmod` file from `mods\<version>\` (and from `Aslain_custom_mods\mods\version\` if you put it there). The game's own crosshair comes straight back. Nothing else was changed.

---

## When it steps aside

A wrong crosshair is worse than the stock one, so NGX hands the game's own crosshair back rather than guess.

- **Artillery.** There is no artillery support: on an SPG NGX stands down for the whole battle, and that is deliberate.
- **A special gun NGX does not know yet**, such as one added in a later game update. The stock crosshair stays for that battle. Every special gun in World of Tanks 2.4.2.2 has its own reticle (see [Special guns](#special-guns)).
- **Whenever the game's crosshair would be hidden anyway:** the interface is off, you are in a view other than arcade or sniper, you are dead, or you are watching another tank.
- **If something it depends on has changed**, after a game update or because of another mod, it stands down for the battle and leaves one line in the game's log saying why.

## Fair play

NGX shows you your own gun, your own tank, and what the game's own shot check already works out for the spot under your gun. Nothing else.

It only shows things, with one exception you can turn off: faster aim updates, on by default, sends the game server your own aim point more often and drops the short hold after each shot. It never moves your aim for you, and turret speed, dispersion and aim time stay the server's.

- No lead calculation and no aim assistance.
- No enemy reload timers.
- No enemy aim points.
- No changes to the armor overlay (the Armor Flashlight).
- No telemetry. The only outside network access is the [update notice](#updates), which reads one small file and sends nothing about you.

It replaces no game files, and it never writes to your saved game settings.

---

## Compatibility

- **Game version:** World of Tanks 2.4.2.2 (NA client tested). Other regions and Lesta are not tested.
- **Other crosshair mods:** it cannot run alongside a mod that replaces the crosshair itself (the classic Flash crosshair packs). Remove those first.
- **Mods that add to the battle interface without replacing the crosshair** are fine. Its shot feedback is built to work on top of another mod's hook (such as In-Battle Statistics); I have not verified that in game.
- **Mod Menu:** optional for the reticle, needed for the settings page, its preview, its tooltip pictures and the Switch style key. Aslain's Mod Menu is the one I build for. You do not need Aslain's modpack for it: [download the menu](https://github.com/Aslain/modmenu/releases/latest) and the [OpenWG Gameface](https://gitlab.com/openwg/wot.gameface/-/releases) loader it runs on, and put both `.wotmod` files in your `mods/<game version>` folder. If you use his modpack, you may already have both.
- **Needs nothing else.** No other mod or library has to be installed.

## Tested

- **Played in my own live battles** on the NA client: the crosshair itself, the battle panel and faster aim updates, with a turret and with a fixed siege mode gun.
- **Covered by my offline tests and a few replays, mostly not yet seen in a live battle of mine:** the [special guns](#special-guns). If one looks wrong on your tank, tell me which tank it is.
- **Not in it, on purpose:** artillery, where the game's own crosshair stays.

The tank on this page is mine, in my own screenshot. The numbers on it are examples, not that tank's real armor.

## FAQ

**I still see the game's crosshair.**
Either you are in a tank it steps aside for (see [When it steps aside](#when-it-steps-aside)), or the file isn't in the folder the running game reads. Check that it's in the `mods\<version>\` folder that matches the version in `version.xml`, in the install you actually launch. Steam and Wargaming Game Center installs are separate folders.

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
- Also from me: [NextGen Minimap](https://github.com/VagueDustin/wot-nextgen-minimap), my battle minimap, [NextGen Battle Tracker](https://github.com/VagueDustin/wot-nextgen-battle-tracker), my animated team health panel, and [Hollow Bell](https://github.com/VagueDustin/wot-hollow-bell) and [Sergeant Biscuit](https://github.com/VagueDustin/wot-sergeant-biscuit), two crew voices that react to your battle.

<div align="center"><sub>Provided by VagueDustin Enterprises™.</sub></div>
