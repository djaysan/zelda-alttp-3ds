<h1 align="center">A Link to the Past 3DS</h1>

<p align="center">
  <strong>Return to Hyrule. Keep the map close.</strong><br>
  A Link to the Past, adapted for two Nintendo 3DS screens.
</p>

<p align="center">
  <strong>This is djaysan's fork.</strong> Esteban's v4.2 with stereoscopic 3D on Old 3DS,<br>
  a bottom screen in the style of A Link Between Worlds and a walkthrough tab.
  <a href="#this-fork">See what it adds</a>.
</p>

<p align="center">
  <a href="#this-fork">This fork</a> ·
  <a href="#download-and-installation">Download</a> ·
  <a href="#features">Features</a> ·
  <a href="#documentation">Documentation</a> ·
  <a href="CHANGELOG.md">Changelog</a> ·
  <a href="#community-and-bug-reports">Community</a>
</p>

<p align="center">
  <a href="https://github.com/EstebanPdN/zelda-alttp-3ds/releases/tag/v4.1"><img src="docs/badges/version.svg" alt="Stable release: v4.1" height="22"></a>
  <a href="#download-and-installation"><img src="docs/badges/platform.svg" alt="Nintendo 3DS" height="22"></a>
  <a href="#updates"><img src="docs/badges/updater.svg" alt="Updates: built in" height="22"></a>
  <a href="#license-and-legal-notice"><img src="docs/badges/license.svg" alt="Component-specific licenses" height="22"></a>
</p>

<p align="center">
  <img width="1200" alt="alttp" src="docs/images/showcase-albw.webp" />
</p>

<p align="center">
  <a href="https://estebanpdn.github.io/"><img src="docs/images/website.svg" alt="Visit Esteban’s Forge" width="142" height="46"></a>
  <a href="https://discord.com/servers/esteban-s-forge-1533248895663210506"><img src="docs/images/discord-official.svg" alt="Join our Discord community" width="166" height="46"></a>
  <!-- <a href="https://ko-fi.com/estebanpdn"><img src="docs/images/kofi.svg" alt="Support EstebanPdN on Ko-fi" width="190" height="46"></a> -->
  <a href="https://www.patreon.com/c/EstebanPdN"><img src="docs/images/patreon.svg" alt="Support EstebanPdN on Patreon" width="216" height="46"></a>
</p>

Nintendo 3DS dual-screen port of Zelda3.

This project was developed with the help of [OpenAI Codex](https://openai.com/codex/) and [Claude Code](https://claude.com/product/claude-code). Learn more about the development process [here](AI_DEVELOPMENT.md).

This project is based on open-source work from:

- Original reverse-engineered Zelda3 engine: https://github.com/snesrev/zelda3
- Android port base: https://github.com/Waterdish/zelda3-android
- Dual-screen Android branch used as the 3DS source base:
  https://github.com/samyost1/zelda3-android

No ROM or extracted game asset package is distributed in this repository. Each
user must provide their own legally obtained USA, unheadered ROM on their own
3DS SD card.

Version [4.1](docs/v4.1.md) adds Japanese game and menus, direct `.zspr` skins,
language corrections and fixes for WIDE, maps, menus and new randomizer seeds.
Experimental [4.2-E2](docs/v4.2-E2.md) adds Simplified Chinese and revised WIDE scenery. Stable 4.1 remains available.
The development version supports nine languages, character mods, a native randomizer and
fifteen quality-of-life options.
See [development and build boundaries](docs/development.md) for source organization
and the disabled developer scenarios.

## This fork

Everything in [EstebanPdN/zelda-alttp-3ds](https://github.com/EstebanPdN/zelda-alttp-3ds)
v4.2 (widescreen, languages, randomizer, quality-of-life options), plus:

- **Stereoscopic 3D** on Old 3DS and Old 3DS XL. This part is offered upstream
  in [pull request #52](https://github.com/EstebanPdN/zelda-alttp-3ds/pull/52).
- **A bottom screen in the style of A Link Between Worlds:** wood frame,
  parchment maps, gold X/Y/B slots, stone tabs and a status bar with hearts,
  magic, rupees, bombs, arrows and keys. The settings menus use the same stone
  rows. Menus keep all 9 of Esteban's languages.
- **A GUIDE tab** that shows your own walkthrough on the bottom screen.

There are no release builds of this fork. The downloads below are Esteban's
releases, which don't include these changes. To play this version, build it
yourself (see [Building](#building)).

More 3DS, DS and handheld projects and guides on [RetroModLab](https://www.retromodlab.com).

If you enjoy what this fork adds, you can support my work:

[<img src="https://storage.ko-fi.com/cdn/kofi2.png?v=6" alt="Buy Me a Coffee at ko-fi.com" height="36">](https://ko-fi.com/H2H81I6YY1)

### Screens

<table>
  <tr>
    <td width="50%" align="center"><img src="docs/images/screens/bottom-map.png" width="320" alt="Overworld map on a parchment scroll beside the X, Y and B item slots"><br><sub>Overworld map</sub></td>
    <td width="50%" align="center"><img src="docs/images/screens/bottom-dungeon.png" width="320" alt="Eastern Palace map with floor tabs and the current room in gold"><br><sub>Dungeon map</sub></td>
  </tr>
  <tr>
    <td width="50%" align="center"><img src="docs/images/screens/bottom-items.png" width="320" alt="Item grid with the equipped item ringed in gold"><br><sub>Items: tap one to equip it</sub></td>
    <td width="50%" align="center"><img src="docs/images/screens/bottom-gear.png" width="320" alt="Equipment, bottles, pendants, crystals and heart pieces"><br><sub>Gear</sub></td>
  </tr>
</table>

### Stereoscopic 3D

<p align="center">
  <img src="docs/images/screens/3d-links-house.gif" width="380" alt="Link's house: the plateau, its cliffs and Link at different depths, flipping between the left and right eye">
  <img src="docs/images/screens/3d-pyramid.gif" width="380" alt="Dark World pyramid: statues standing up from the ground in 3D, flipping between the left and right eye">
</p>
<p align="center"><sub>Left and right eye from console dumps of an earlier build with terrain depth on. The depth is exaggerated so it shows on a flat screen.</sub></p>

3D works on Old 3DS and Old 3DS XL, where the PICA200 GPU draws each frame
twice. New 3DS and 2DS stay in 2D.

1. Open Settings > Screen and set **3D DEPTH** to LOW, MID or HIGH.
2. Raise the 3D slider.

The HUD stays on the screen plane, and depth comes from the order of the SNES
layers. `Stereo3DTerrain = 1` in `zelda3.ini` turns on terrain depth instead:
the game's collision data gives ledges, cliffs and stairs their height. It is
experimental and still shows glitches in places.

On an Old 3DS XL outdoors, this build runs at 50 fps in 2D and 35 fps with 3D on.

<p align="center"><img src="docs/images/screens/bottom-settings-screen.png" width="320" alt="Screen settings with the 3D DEPTH row set to MID"><br><sub>Settings > Screen > 3D DEPTH</sub></p>

### Walkthrough on the bottom screen

The GUIDE tab reads `sdmc:/3ds/Zelda 3DS/guide.txt`. No walkthrough is
included, because guides belong to their authors. Make your own copy from a
plain-text GameFAQs walkthrough:

```sh
python3 tools/secondscreen/make_guide.py FAQ.txt guide.txt --author "Devin Morgan" --no-toc Overworld
```

Copy `guide.txt` to `sdmc:/3ds/Zelda 3DS/`, next to your ROM. The converter
was built and tested with Devin Morgan's FAQ/Walkthrough. Other walkthroughs
whose chapter headings look like `-= 5. Walkthrough -=` should also work. The
guide text itself is shown as plain ASCII.

- **CONTENTS** lists the chapters. Tap one for its places, then tap a place to
  jump there.
- Drag the text to scroll, tap the upper or lower half to turn a page, or drag
  the scrollbar.
- Your reading position is saved per profile.

<table>
  <tr>
    <td width="33%" align="center"><img src="docs/images/screens/bottom-guide-chapters.png" width="260" alt="Guide contents with chapter buttons"><br><sub>Chapters</sub></td>
    <td width="33%" align="center"><img src="docs/images/screens/bottom-guide-places.png" width="260" alt="A chapter's places in a two-column grid of buttons"><br><sub>Places</sub></td>
    <td width="33%" align="center"><img src="docs/images/screens/bottom-guide-reading.png" width="260" alt="Walkthrough text on a parchment page with a scrollbar"><br><sub>Reading</sub></td>
  </tr>
</table>
<p align="center"><sub>Walkthrough text in the screenshots: Devin Morgan's FAQ/Walkthrough from GameFAQs.</sub></p>

## Features

<table>
  <tr>
    <td width="50%" valign="top"><strong>Return to Hyrule</strong><br>A native dual-screen adaptation based on Zelda3 and its Android ports.</td>
    <td width="50%" valign="top"><strong>Made for two screens</strong><br>400×240 gameplay above; live maps, gear, items and touch settings below.</td>
  </tr>
  <tr>
    <td width="50%" valign="top"><strong>Choose your view</strong><br>Wide, stretched and original presentation, with persistent per-ROM settings and turbo options.</td>
    <td width="50%" valign="top"><strong>Keep it current</strong><br>Stable / Pre-release updates, on-device ROM extraction and quick diagnostic checkpoints.</td>
  </tr>
</table>

### Feature details

- Top screen: 400x240 gameplay.
- Bottom screen: 320x240 live map, dungeon map, gear view, item selection and
  touch settings.
- First launch extracts `zelda3_assets.dat` locally from the user's ROM.
- Display modes: wide mod, stretched original and original aspect.
- Turbo speed: off, x2, x3, x4 or x5.
- New 3DS: ZL or C-stick can hold turbo when turbo is enabled.
- Quick diagnostics: press `L + R + A` to create a dump with memory files,
  physical 400x240/320x240 screen captures, raw display framebuffers and a
  validated `load-state.bin` checkpoint. Audio pauses during capture and a
  `DUMP SAVED` notice confirms complete success on the top screen.
- Developer settings can load the newest dump checkpoint for the active ROM
  profile and optionally show the current FPS on the top screen.
- PICA200/Citro2D presentation for both screens with nearest-neighbor sampling
  and RGB565 display output.
- PICA200 GPU rendering on Old 3DS, with automatic software fallback for
  unsupported effects. New 3DS uses its existing CPU renderer.
- Native 400x240 WIDE mode, fixed-camera edge corrections and persistent
  per-ROM display, zoom, turbo and control settings.
- Responsive map controls and independent heart updates on Old 3DS.
- Fixed-step 60 Hz gameplay timing with bounded catch-up instead of making
  game speed depend on when a VBlank wait returns.
- Parallel PPU scanline rendering on Core 0 and Core 1, plus Core 2 on New 3DS,
  with persistent tile-row caches and frame-time diagnostics in quick dumps.
- HOME Menu banner uses a lightweight custom CGFX 3D logo model with the
  supplied hover sound converted to a short PCM WAV.

<a id="installation"></a>

## Download and installation

<p>
  <a href="https://github.com/EstebanPdN/zelda-alttp-3ds/releases/download/v4.1/zelda3-3ds-v4.1.cia"><img src="docs/images/download-cia.svg" alt="Download A Link to the Past 3DS CIA" width="210" height="46"></a>
  <a href="https://github.com/EstebanPdN/zelda-alttp-3ds/releases/download/v4.1/zelda3-3ds-v4.1.3dsx"><img src="docs/images/download-3dsx.svg" alt="Download Homebrew Launcher 3DSX" width="210" height="46"></a>
</p>

**Stable: [v4.1](https://github.com/EstebanPdN/zelda-alttp-3ds/releases/tag/v4.1).**

Install the CIA, then create this directory on the SD card:

```text
sdmc:/3ds/Zelda 3DS/
```

Place a legally obtained USA, unheadered ROM there. The preferred filename is
`zelda3.sfc`, but the setup also accepts other `.sfc` or `.smc` filenames.

On first launch, press A to validate the ROM and extract the assets. The ROM is
read locally and is never copied into the CIA.

If you’re using a translated/patched ROM, put both the clean USA ROM and the patched ROM in `sdmc:/3ds/Zelda 3DS/`.

The port should use the clean ROM for the original assets and the patched ROM for the translated text. Translation patches may work this way, but gameplay hacks are not guaranteed to be compatible.

Audio requires:

```text
sdmc:/3ds/dspfirm.cdc
```

Luma3DS can create this file from the console's own firmware through Rosalina's
`Dump DSP firmware` command.

## Releases

Every GitHub release includes:

- installable CIA
- Homebrew Launcher 3DSX
- QR code for scanning the CIA URL from FBI on a 3DS

GitHub supplies automatic source-code archives for each tag.
The release page shows the QR code, a short changelog and bug-report instructions.
Detailed development notes are preserved inside the source snapshot.

Latest stable release: [v4.1](https://github.com/EstebanPdN/zelda-alttp-3ds/releases/tag/v4.1)

See [CHANGELOG.md](CHANGELOG.md) for the changes since v2.8.

## Bug reports

Press `L + R + A` while the issue is visible and attach the resulting dump from:

`sdmc:/3ds/Zelda 3DS/dumps/`

## Documentation

- [Repository map and maintenance conventions](docs/REPOSITORY.md)


| Guide | Purpose |
| --- | --- |
| [3DS controls and diagnostics](platform/3ds/README.md) | Platform setup, input and bug-report captures. |
| [Updates](#updates) | Channels, release notes, installation and restart behavior. |
| [Building](#building) | Toolchain, SDL2 source and CIA packaging. |
| [Changelog](CHANGELOG.md) | Version history and changes. |

## Building

Requirements:

- devkitARM, libctru and 3ds-cmake under `DEVKITPRO`
- `makerom` and `bannertool` for CIA packaging
- the vendored SDL2 source in `third_party/SDL2`
- `banner.cgfx` is prebuilt in `platform/3ds/assets`; it was generated from
  the supplied 2.0 Blender logo model.

Build:

```sh
chmod +x platform/3ds/build.sh
platform/3ds/build.sh
```

The script builds the 3DSX and CIA under `build-3ds/game/`.

## License and legal notice

The Zelda3 engine retains the **MIT license** and copyright notices in
[engine/LICENSE.txt](engine/LICENSE.txt), which also contains the Opus notice.
SDL2, SDL2_mixer and other dependencies retain their own licenses. These
component licenses do not grant rights to Nintendo game content.

This repository contains only source code, build scripts, redistributable port
assets and patch/extraction logic. It does not include a ROM, extracted game
assets, or `zelda3_assets.dat`.

Users are responsible for providing their own legally obtained compatible ROM.

## Credits

This port builds on **snesrev**, **Waterdish**, **samyost1** and **JeodC**.
Thanks to [999sian](https://github.com/999sian), [arth78](https://github.com/arth78), [Archaistic](https://github.com/Archaistic) and everyone who submitted
patches, tested builds, opened issues or suggested improvements.

Special thanks to [Snipy44300](https://github.com/Snipy44300) for the community
pack and French Canadian work, and to the original mod, skin and translation
authors. 3D banner work is by [Phibonacci](https://github.com/Phibonacci), based
on the model by [TiraArt](https://sketchfab.com/TiraArt).

See **[full credits and contribution links](CREDITS.md)** for the PR authors,
reporters, the community pack's original creators, the six bundled skin artists,
translation teams, randomizer sources and other reused work.

## Updates

In Settings > Update, choose Stable or Pre-release. Tap the release name to
read its changelog on the top screen, with Prev/Next below for more pages.
Choose Download Update and confirm installation, then reopen the game.
Save in-game before installing. Startup checks also indicate newer releases.

Version [v4.1](https://github.com/EstebanPdN/zelda-alttp-3ds/releases/tag/v4.1)
is the latest stable release. Select the Stable channel to install it.

Settings is Screen, Turbo Speed, Developer, Update, Restart. Restart returns to
the startup home and starts the game fresh; existing saves remain.

Version 3.1 uses the native HID contact flag for touch press and release detection,
including startup and releases with residual coordinates. Physical coordinates
remain protected from SDL viewport transforms. The last 32 touch selections
are included in diagnostic dumps. Use the FBI QR if touch controls prevent
opening Update.

## Community and bug reports

[Join the project Discord](https://discord.com/servers/esteban-s-forge-1533248895663210506) for updates, testing,
suggestions and support. Use [GitHub issues](https://github.com/EstebanPdN/zelda-alttp-3ds/issues)
for reproducible reports, including your version, console model and steps to
reproduce the problem. Review diagnostic captures before sharing them.

---

<p align="center">
  <a href="https://estebanpdn.github.io/">Esteban’s Forge</a> ·
  <a href="https://discord.com/servers/esteban-s-forge-1533248895663210506">Discord</a> ·
  <a href="#documentation">Documentation</a> ·
  <a href="#license-and-legal-notice">License and notices</a><br>
  <sub>An independent fan project. Game names and content belong to their respective owners.</sub>
</p>
