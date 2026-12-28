# Sakura Wars 3: Is Paris Burning? — English translation (Dreamcast)

A fan translation of *Sakura Taisen 3: Paris wa Moeteiru ka* (Sega / Red / Overworks, Dreamcast, 2001), サクラ大戦3 ～巴里は燃えているか～. **Version 1.0**, 3 discs.

Ogami is sent to Paris to lead the new Paris Combat Revue: Erica Fontaine, Glycine Bleumer, Coquelicot, Lobelia Carlini and Hanabi Kitaoji.

![Sakura Wars 3: Is Paris Burning? in English](docs/media/sakura-wars-3-en.gif)

| | | |
|---|---|---|
| ![](docs/media/01_theater.png) | ![](docs/media/02_blue-eye.png) | ![](docs/media/03_lord-laurence.png) |
| ![](docs/media/04_inspector.png) | ![](docs/media/05_ciseaux.png) | ![](docs/media/06_paris-combat-revue.png) |
| ![](docs/media/07_film.png) | ![](docs/media/08_minigame.png) | ![](docs/media/09_menu.png) |

## Translation status

| Part | Status |
|---|---|
| Story, choices, battles, voiced lines, bonus mode | English |
| Menus, save screens, minigames, item viewer, title logo | English |
| Movies | Subtitles and title cards |
| Staff roll | English |
| Songs in movies | Not subtitled |
| Dream Passport web browser on the disc | Japanese |
| Shop signs, posters, seals and emblems inside the artwork | Japanese |

No honorifics. One glossary keeps names, places and terms the same in all eight Dreamcast games of the series.

The other games: [Sakura Wars](https://github.com/second-save/sakura-wars-1-en), [Sakura Wars 2](https://github.com/second-save/sakura-wars-2-en), [Sakura Wars 4](https://github.com/second-save/sakura-wars-4-en), [The Struggles of Ichiro Ogami](https://github.com/second-save/struggles-of-ichiro-ogami-en), [Kinematron](https://github.com/second-save/sakura-wars-kinematron-en), [Sakura Wars Online](https://github.com/second-save/sakura-wars-online-en).

## Applying the patch
You need your own copy of the game as GDI. On each disc only the last data track changes:

| track03.bin | Japanese SHA-1 | patched SHA-1 |
|---|---|---|
| Disc 1 | `9fcfc0952d29b18f7442ca2b3549a04a029b4774` | `9cbaefc005fa0a373be69c44361a99a43a46d4df` |
| Disc 2 | `f9f87d2a471ee7f6eed57040b78457e45b50ced2` | `922621146ee400d6d1f25fed4226aaf1f4675234` |
| Disc 3 | `50a1e6697b96c9038b593a34b4fa8b02ea0b383d` | `3253470f3facdc0081e7d2cbe5ec705a79c4173b` |

Download the zip from the [Releases page](https://github.com/second-save/sakura-wars-3-en/releases/latest) and apply it with [xdelta3](https://github.com/jmacd/xdelta) or [Delta Patcher](https://github.com/marco-calautti/DeltaPatcher):

```
xdelta3 -d -s track03.bin disc1-track03.xdelta track03.en.bin   # Disc 1
xdelta3 -d -s track03.bin disc2-track03.xdelta track03.en.bin   # Disc 2
xdelta3 -d -s track03.bin disc3-track03.xdelta track03.en.bin   # Disc 3
```

Put each new file in place of `track03.bin`, under the same name, and keep the `.gdi` and the other tracks. A checksum error means your image is a different dump.

## Known issues
- Tested in the Flycast emulator only, not on a real Dreamcast. It was checked by jumping to scenes and battles, not by playing from start to finish. If a line overflows, reads wrong or a scene misbehaves, please open an issue with a screenshot.
- Battles 7, 9, 11, 12, 14 and 16 were never seen running; most others only at their opening.
- The "Capt." and "Vice Capt." plates were only checked as pictures.
- Movie dialogue was transcribed from the sound by machine; a few short lines are best guesses.
- Staff and voice actor names were read from kanji; readings of less known people are guesses.
- A few suggestive lines about underage characters were reworded. No story content was removed; the voices still say the original.
- Saves from the Japanese version were not tested with the patch: start a new game.

## Building from source
This repository holds the shared source of all eight translations. Python 3 with `numpy` and `pillow`, ffmpeg, xdelta3 and your own discs; `AGENTS.md` lists the commands, `docs/status.md` what was checked, `docs/formats-*.md` the file formats, `glossary.md` the names.

Unofficial fan work, not affiliated with Sega or Red. No game data is distributed: do not ask for discs or pre-patched images. Translated with AI assistance (Claude) and checked in the emulator.

If you enjoy it: [ko-fi.com/second_save](https://ko-fi.com/second_save)
