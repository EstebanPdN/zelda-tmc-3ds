<h1 align="center">The Minish Cap 3DS</h1>

<p align="center">
  <a href="https://github.com/EstebanPdN/zelda-tmc-3ds/releases"><img src="https://img.shields.io/github/v/release/EstebanPdN/zelda-tmc-3ds?include_prereleases&amp;sort=date&amp;display_name=tag&amp;label=release&amp;color=207451" alt="Newest release including prereleases" height="22"></a>
  <a href="#download-and-installation"><img src="https://img.shields.io/badge/dynamic/xml?url=https%3A%2F%2Festebanpdn.github.io%2Fforge-store.html&amp;query=%28%2F%2F%2A%5B%40data-store-repo%3D%27EstebanPdN%2Fzelda-tmc-3ds%27%5D%2F%2F%2A%5B%40class%3D%27store-chip+is-console%27%5D%29%5B1%5D&amp;label=platform&amp;color=466982" alt="3DS compatibility in the Forge catalog" height="22"></a>
  <a href="https://github.com/EstebanPdN/zelda-tmc-3ds/releases"><img src="https://img.shields.io/github/downloads/EstebanPdN/zelda-tmc-3ds/total?label=downloads&amp;color=29698A" alt="Downloads of all GitHub release assets, including checksums and QR codes" height="22"></a>
  <a href="https://github.com/EstebanPdN/zelda-tmc-3ds/actions/workflows/build-3ds.yml"><img src="https://img.shields.io/github/actions/workflow/status/EstebanPdN/zelda-tmc-3ds/build-3ds.yml?branch=main&amp;label=build" alt="Status of build" height="22"></a>
  <a href="https://github.com/EstebanPdN/zelda-tmc-3ds"><img src="https://img.shields.io/github/stars/EstebanPdN/zelda-tmc-3ds?style=flat&amp;color=a56c19&amp;label=stars" alt="GitHub stars" height="22"></a>
</p>

<p align="center">
  <img width="1200" alt="The Minish Cap on Nintendo 3DS with Link in Hyrule Town and the map on the touch screen" src="docs/images/showcase-rounded.webp" />
</p>

<p align="center">
  <strong>A small hero. A two-screen adventure.</strong><br>
  The Minish Cap, adapted for Nintendo 3DS.
</p>

<p align="center">
  <a href="#download-and-installation">Download</a> ·
  <a href="#features">Features</a> ·
  <a href="#controls">Controls</a> ·
  <a href="#documentation">Documentation</a> ·
  <a href="https://github.com/EstebanPdN/zelda-tmc-3ds/releases">Changelog</a> ·
  <a href="docs/CONTRIBUTING.md">Contribute</a> ·
  <a href="#community-and-bug-reports">Community</a>
</p>

<p align="center">
  <a href="https://estebanpdn.github.io/"><img src="docs/images/website.svg" alt="Website" width="142" height="46"></a>
  <a href="https://estebanpdn.github.io/discord"><img src="docs/images/discord-official.svg" alt="Join Discord" width="166" height="46"></a>
  <a href="https://www.youtube.com/@EstebansForge"><img src="https://raw.githubusercontent.com/EstebanPdN/CitroGX/1954162cdf331aaa0b5793b4b95fcc43497b8c1d/docs/images/youtube.svg" alt="YouTube" width="142" height="46"></a>
  <a href="https://www.patreon.com/c/EstebanPdN"><img src="docs/images/patreon.svg" alt="Support on Patreon" width="216" height="46"></a>
</p>

<!-- <a href="https://ko-fi.com/estebanpdn"><img src="docs/images/kofi.svg" alt="Support EstebanPdN on Ko-fi" width="190" height="46"></a> -->

I ported *The Legend of Zelda: The Minish Cap* to Old and New Nintendo 3DS using [Project Picori](https://github.com/999sian/tmc) and the [dual-screen Android port](https://github.com/samyost1/tmc-android).

This project was developed with the help of [OpenAI Codex](https://openai.com/codex/) and [Claude Code](https://claude.com/product/claude-code). Learn more about the development process [here](AI_DEVELOPMENT.md).

<a id="feature-details"></a>

## Features

<table>
  <tr>
    <td width="50%" valign="top">
      <p><img src="https://raw.githubusercontent.com/EstebanPdN/estebanpdn.github.io/8a0bf8b0bfa7a591c1e2abbf6f262931583fd488/public/assets/captures/the-minish-cap/04-minish-woods.webp" width="100%" alt="Link in Minish Woods beside the live map"></p>
      <strong>Find your way through Hyrule</strong><br>Follow Link on the touch screen and check the dungeon map as you explore.
    </td>
    <td width="50%" valign="top">
      <p><img src="https://raw.githubusercontent.com/EstebanPdN/estebanpdn.github.io/8a0bf8b0bfa7a591c1e2abbf6f262931583fd488/public/assets/captures/the-minish-cap/07-crenel-cave.webp" width="100%" alt="Link digging in Mount Crenel beside the item screen"></p>
      <strong>Switch items by touch</strong><br>Tap the lower screen to equip items while the action stays on the upper screen.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <p><img src="https://raw.githubusercontent.com/EstebanPdN/estebanpdn.github.io/8a0bf8b0bfa7a591c1e2abbf6f262931583fd488/public/assets/captures/the-minish-cap/03-picori-festival.webp" width="100%" alt="The Picori Festival and the Quest tab with a Piece of Heart"></p>
      <strong>Track your quest</strong><br>Open the Quest tab to check your progress and see the Pieces of Heart you’ve collected.
    </td>
    <td width="50%" valign="top">
      <p><img src="https://raw.githubusercontent.com/EstebanPdN/estebanpdn.github.io/8a0bf8b0bfa7a591c1e2abbf6f262931583fd488/public/assets/captures/the-minish-cap/12-display-options.webp" width="100%" alt="The Screen settings beside a scene in Hyrule Town"></p>
      <strong>Choose your view</strong><br>Pair Wide, Original or Stretch with Blur, Bilinear or Pixel Perfect. The game remembers your settings.
    </td>
  </tr>
</table>

<p align="center">
  <a href="https://estebanpdn.github.io/the-minish-cap.html#gallery">Explore the gallery</a> ·
  <a href="https://estebanpdn.github.io/the-minish-cap.html#display-guide">Compare screen settings</a>
</p>

<a id="installation"></a>
<a id="releases"></a>

## Download and installation

<p align="center">
  <a href="https://github.com/EstebanPdN/zelda-tmc-3ds/releases/tag/v2.2"><strong>v2.2 · FBI QR and checksums</strong></a> · <a href="https://github.com/EstebanPdN/zelda-tmc-3ds/releases/latest">Latest stable release</a>
</p>

<p align="center">
  <a href="https://github.com/EstebanPdN/zelda-tmc-3ds/releases/download/v2.2/tmc-3ds-v2.2.cia"><img src="docs/images/download-cia.svg" alt="Download CIA (v2.2)" width="210" height="46"></a>
  <a href="https://github.com/EstebanPdN/zelda-tmc-3ds/releases/download/v2.2/tmc-3ds-v2.2.3dsx"><img src="docs/images/download-3dsx.svg" alt="Homebrew 3DSX (v2.2)" width="210" height="46"></a>
</p>

1. Install the **CIA** with FBI or open the **3DSX** with the Homebrew Launcher.
2. Create `sdmc:/3ds/The Minish Cap 3DS/` on your SD card.
3. Copy your own clean **USA or European Game Boy Advance ROM** into that folder. Any filename ending in `.gba` works. Launch the game to detect the region automatically.

<a id="recommended-rom"></a>

**I recommend the European version.** It includes English and received the most testing. The port includes the [European gameplay changes](docs/eu-backport.md), so you can use the original ROM without patching or converting it.

<details>
<summary>Check your ROM, map or audio</summary>

| Region | Clean ROM SHA-1 |
| --- | --- |
| [Europe](docs/roms/tmc_eu.sha1) | `cff199b36ff173fb6faf152653d1bccf87c26fb7` |
| [USA](docs/roms/tmc.sha1) | `b4bd50e4131b027c334547b4524e2dbbd4227130` |

The lower screen stays black during the opening Picori legend. The overworld map shows a stone frame until Link receives the map.

<a id="audio"></a>

If there’s no sound, open Luma3DS’s Rosalina menu, choose **Miscellaneous options → Dump DSP firmware** and restart the game.

</details>

<a id="updates"></a>

**Updating an existing installation?** Keep your `.sav` and companion files. Save first, then open **Settings → Update**, choose **Stable** or **Pre-release** and tap the version to read its changelog. **Download Update** installs over Wi-Fi and closes the app when it finishes.

<a id="performance"></a>

## Controls

| Input | Action |
| --- | --- |
| Circle Pad or D-Pad | Move Link and navigate menus. |
| A / B | Use the items assigned to each button. |
| L / R, START / SELECT | Use the original Game Boy Advance controls. |
| Touch screen | Switch between Quest, Map and Items, equip items or open Settings. |
| C-Stick on New 3DS | Hold in any direction for turbo. Choose 2× to 5× in Gameplay settings. |

## Documentation

| Guide | What you’ll find |
| --- | --- |
| [Esteban’s Forge](https://estebanpdn.github.io/the-minish-cap.html#faq) | Installation, display settings and save transfers. |
| [3DS guide](platform/3ds/README.md#display) | Screen modes, sound and controls. |
| [Documentation index](docs/README.md) | Regional changes, engine notes and reference material. |
| [Repository map](docs/REPOSITORY.md) · [Architecture](docs/ARCHITECTURE.md) | Game code and 3DS platform files. |
| [Development](docs/DEVELOPMENT.md) · [Tests](tools/tests/README.md) | Build instructions and regression checks. |

<a id="building"></a>

<details>
<summary>Build the CIA and 3DSX from source</summary>

Install devkitPro with devkitARM, libctru, Citro2D, Citro3D and CMake. CIA packaging also requires `makerom` and `bannertool`.

```sh
chmod +x platform/3ds/build.sh
./platform/3ds/build.sh
```

The packages go into `build-3ds/game/`. Neither includes a ROM.

</details>

<a id="diagnostics"></a>

## Community and bug reports

[Join the Discord](https://estebanpdn.github.io/discord) for help and testing. [Report a bug](https://github.com/EstebanPdN/zelda-tmc-3ds/issues/new?template=bug_report.yml) with your console model, port version, ROM region and the steps to reproduce it. You can also [check existing issues](https://github.com/EstebanPdN/zelda-tmc-3ds/issues).

Press **L + R + A** while the problem is visible to save a report in `sdmc:/3ds/The Minish Cap 3DS/dumps/`. Review captures before sharing. Keep memory dumps, game files and saves private.

<details>
<summary>Replay a diagnostic checkpoint</summary>

Open **Settings → Developer → Load State** and confirm to load the newest numbered dump. The game checks the ROM region and rejects damaged checkpoints. Gameplay dumps contain `load-state.bin`. Older dumps with only `save-state.bin` resume at the saved checkpoint.

</details>

## Credits

* [samyost1/tmc-android](https://github.com/samyost1/tmc-android) — dual-screen Android source base used for this port
* [Project Picori](https://github.com/999sian/tmc) — native Minish Cap engine and port infrastructure
* [Raekwon1603/tmc-android](https://github.com/Raekwon1603/tmc-android) — Android packaging and platform work behind the dual-screen fork
* [zeldaret/tmc](https://github.com/zeldaret/tmc) — original decompilation
* Esteban PDN — Nintendo 3DS port and release maintenance

## Use of AI

Everyone has explicit permission to let AI tools and agents access, clone and index this repository. You may provide EstebanPdN’s original code and documentation in this repository to any AI system for context, training or fine-tuning. You may also use AI to adapt and reuse those contributions in new projects, including commercial ones, without asking for further permission. Follow the licenses that apply to the code you use and keep all required notices. This permission excludes game data, game images and other third-party materials.

## License and legal notice

Original port contributions are distributed under **GNU GPL v3.0 or later**.
See [LICENSE](LICENSE) for the full terms and [COPYRIGHT.md](docs/legal/COPYRIGHT.md) for scope and attribution.

Each release's **Source code** download contains the corresponding application
and library sources and build scripts. The 3DS build uses **agbplay** by ipatix
and contributors under **LGPL v3.0**. Its [notice](src/third_party/agbplay_core/LICENSE)
and [license text](src/third_party/agbplay_core/COPYING.LESSER) are included. You may modify
that library and rebuild the CIA or 3DSX with the documented build command.

Third-party components retain their respective licenses as listed in [THIRD-PARTY-LICENSES.md](docs/legal/THIRD-PARTY-LICENSES.md).

Nintendo owns *The Legend of Zelda*, *The Minish Cap*, and all associated game content.

This is an unofficial fan-made project and is not affiliated with or endorsed by Nintendo.

No ROM, extracted Nintendo game assets, save data, or firmware is distributed with this project.
