# Street Fighter II Turbo — SNES Arcade Restoration

<p align="center">
  <img src="docs/logo.png" width="512" alt="Street Fighter II Turbo: Hyper Fighting title logo">
</p>

A patch for the SNES **Street Fighter II Turbo** (US) that brings back arcade content the 1993 port
left out and fixes some of its bugs. It also backports features from my SNES ports of *Super Street
Fighter II* and *Super Street Fighter II Turbo*. The game itself **stays Street Fighter II Turbo**:
the same roster, modes, feel, timing and graphics, with the original SNES assets used wherever they exist.

- **Two builds:** a standard **SPC** build and an **MSU-1** build with CD-quality arcade music.
- **Hardware targets:** SD2SNES / FXPak Pro and MiSTer; developed and tested in Mesen 2.
- **Distributed as a BPS patch only.** No ROMs are included; you need your own clean US ROM.

Also by RichPimp: [*Street Fighter II* Arcade Restoration](https://github.com/R1chP1mp/sf2-snes-release) · [*Super Street Fighter II* Arcade Restoration](https://github.com/R1chP1mp/ssf2-snes-release).

---

## Contents

- [Features at a glance](#features-at-a-glance)
- [Features in detail](#features-in-detail)
- [Fixes](#fixes)
- [Considered and left out](#considered-and-left-out)
- [Download and patching](#download-and-patching)
- [Credits](#credits)

---

## Features at a glance

| Area | What's new |
|---|---|
| 🎮 **Game modes** | Star speeds 0–4 in **Normal** (Champion) mode |
| 🏯 **Ryu's stage** | SSF2's sky, clouds and crescent moon, recoloured to SF2 Turbo's palette, with SSF2's parallax |
| 🎬 **Presentation** | Arcade street-scene attract intro · Ryu's whole ending text · Restoration credits |
| 🥋 **Animation** | SSF2 walk-back animations · Zangief's drop-kick landing and body-press windup from SSF2 |
| 🎵 **Music** | Arcade heavy-damage ("pinch") songs for all 12 stages · New **MUSIC** option · Heavy songs in the music test |
| 💿 **MSU-1** | Arcade-behaviour MSU-1 music, including heavy-damage tracks |

---

## Features in detail

### 🎮 Game modes

**Star speeds in Normal mode**
- On the title menu's **NORMAL** line, press left / right to pick 0–4 stars, using the same pacing as Turbo mode.
- The setting is separate from Turbo's and defaults to 0, so **Normal mode plays exactly as before** unless you pick stars.
- Turbo mode keeps its own star setting and its 3-star default.

### 🏯 Ryu's stage

- **SSF2's sky, as SSF2 shows it:** its clouds and crescent moon drift slowly left, recoloured to SF2 Turbo's palette.
- **SSF2's vertical parallax:** in jumps, the sky moves at half the camera's rate, the wall and roof at three quarters, and the floor one to one.
- **The castle stands where SSF2 puts it,** in front of the clouds and on the wall rail.

### 🎬 Presentation

| Feature | Description |
|---|---|
| **Attract intro** | The arcade's street scene now plays before the title on every attract cycle: two fighters square off, one is knocked away, and the camera pans up to the STREET FIGHTER II sign. The scene comes from the Genesis version, recoloured to the arcade's tones, with the arcade intro song leading in. Press Start to skip it. |
| **Ryu's ending** | The first page now shows all of its text. See [Fixes](#fixes). |
| **Credits** | An *Arcade Restoration* credit on the opening screen and a new page at the end of both staff rolls. Both use the game's existing fonts. |

### 🥋 Animation

- **Walk back:** SSF2's walk-back art for Ryu, Ken, Blanka, Guile, Chun-Li, Zangief and Dhalsim replaces the forward walk played in reverse. Balrog walks back as he does in the arcade.
- **Zangief, from SSF2:**
  - his drop kick lands with a handstand and a dive, as in the arcade;
  - his body press has SSF2's windup, with his arms tucked.

### 🎵 Music

- **Heavy-damage music.** When a fighter drops to a third of their health, the stage theme switches to the arcade's faster "pinch" arrangement, as the arcade does. The original SNES only sped up the theme. All 12 stages are converted from the arcade's music data and played on each stage's own SNES instruments. The switch is seamless: the theme plays on while the song loads, with no pause in the fight, and sound effects keep playing.
- **MUSIC option** (OPTION MODE, SPC build): **ARCADE** (default) plays the heavy-damage songs; **NORMAL** keeps the original SNES speed-up.
- **Music test:** the heavy-damage songs are added as **H** entries.

### 💿 MSU-1 build

- The music comes from MSU-1 audio tracks; sound effects and voices still play on the SNES sound chip.
- **The music behaves as in the arcade**, unlike earlier MSU-1 hacks, which let the theme run on through rounds and KOs:
  - every song starts from the top;
  - each round restarts the stage theme;
  - at the end of a round the music fades.
- **Heavy-damage tracks** 50–61 take over when a fighter's health runs low.
- **Music tracks:** included in the MSU-1 zip on the [Releases](https://github.com/R1chP1mp/sf2t-snes-release/releases/latest) page, or download them from [archive.org](https://archive.org/details/street-fighter-ii-turbo-snes-msu).

---

## Fixes

Bugs and gaps in the original SNES release that this patch addresses:

| Original SNES behaviour | Now |
|---|---|
| Ryu's ending showed only the first line of each paragraph on its first page ("...BEGINS, THE CROWD CAN BE HEARD WHISPERING..." and "WHERE IS RYU?" never appeared) | The whole text is shown |
| Normal mode had no speed setting | Star speeds 0–4, defaulting to the original speed |
| Heavy damage only sped up the stage theme | The arcade's own heavy-damage arrangements play |
| No crescent moon over Ryu's stage, as the arcade has | SSF2's sky with its crescent moon |
| No attract-mode street scene | Added before the title |
| The title read STREET FIGHTERII, with no space, on the power-on screen and in both staff rolls | STREET FIGHTER II, with its space (the rolls' timing unchanged) |

Fixes to the patch itself during testing:
- Attract intro: the punch sound plays (it was silent at first), only on the first punch, and with the right sample on later attract cycles.
- The NORMAL line's stars are cleared from the screen when you leave the mode menu.
- Ryu's stage: a roof seam is fixed, the castle's top rows are no longer hidden behind the life-bar band, and the ranking screen after a fight there is dimmed as SF2 Turbo dims it.
- Intro artwork: the blond fighter's eyes repainted (stray orange pixel removed).

---

## Considered and left out

An investigation compared the SNES game with the arcade for other missing content. These items were **deliberately not changed**:

| Item | Decision |
|---|---|
| Burning oil-drum bonus stage | Not ported |
| Vega's stage guitar players | Not added; SNES SSF2 lacks them too |
| Character-select attract demo | Not added |
| Staff roll / initials entry | Already in the SNES game (staff rolls at 6+ stars; a short initials prompt after the last ending page) |

---

## Download and patching

Get the latest version from the **[Releases page](https://github.com/R1chP1mp/sf2t-snes-release/releases/latest)**:

| File | For |
|---|---|
| `Street.Fighter.II.Turbo.Arcade.Restoration.vX.Y.zip` | Standard edition: BPS patch and readme |
| `Street.Fighter.II.Turbo.Arcade.Restoration.vX.Y.MSU-1.zip` | MSU-1 edition: BPS patch, readme, `.msu` file and the music tracks |
| `Street.Fighter.II.Turbo.Arcade.Restoration.RHDN.zip` | Both patches and both readmes, without the music tracks |

**ROM to patch** (No-Intro: *Street Fighter II Turbo (USA)*): 2,621,440 bytes, no copier header, CRC32 `A45CADD6`, SHA-1 `BD88A3189A34F1E652FE03D8E11A0AE9C0DADFA6`.

**How to patch:** open [ROM Patcher JS](https://www.marcrobledo.com/RomPatcher.js/), pick your clean ROM and the `.bps` file, apply, and save the result as `.sfc`. [Floating IPS (Flips)](https://github.com/Alcaro/Flips) works offline. BPS checks the source ROM, so if patching fails, your ROM is not the one listed above. The `readme.txt` in each zip has the full steps, and the MSU-1 setup.

No ROMs are included or distributed here.

---

## Credits

<p align="center">
  <img src="docs/opening.png" width="384" alt="Opening screen with the Arcade Restoration credit">
</p>

- **Arcade restoration:** RichPimp, © 2026
- *Street Fighter II Turbo* © Capcom. This is an unofficial fan patch, not affiliated with or endorsed by Capcom or Nintendo.
