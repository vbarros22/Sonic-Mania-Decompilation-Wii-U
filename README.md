# Sonic Mania for Wii U

Sonic Mania running natively on the Wii U, with the GamePad as a second screen.

Built on the [Sonic Mania decompilation](https://github.com/RSDKModding/Sonic-Mania-Decompilation) and its Retro Engine (RSDKv5). The game data is not included: you need your own copy of Sonic Mania.

**[Download the latest release](https://github.com/vbarros22/Sonic-Mania-Decompilation-Wii-U/releases/latest)**

| TV | GamePad |
|---|---|
| ![Green Hill Zone on the TV, without the HUD](docs/screenshots/tv-green-hill.jpg) | ![The GamePad screen's Game tab at the same moment](docs/screenshots/gamepad-game.png) |

<sub>With TV HUD on Auto, the HUD moves from the TV to the GamePad. Captured on a real Wii U, like every screenshot here.</sub>

## Features

* **The GamePad screen.** While you play on the TV, the GamePad shows its own screen ([see below](#the-gamepad-screen)). It can also mirror the game, sharp at the GamePad's own resolution, or turn its display off.
* **A pause menu on the TV.** Press **−** for a widescreen menu over the game, worked with the buttons ([see below](#the-tv-menu)).
* **Controllers:** the GamePad, the Wii U Pro Controller, and the Wii Remote, held sideways or with a Nunchuk. Tested on a real Wii U.
* **Current game and engine code.** Includes the decompilation's fixes since the first Wii U port, among them faster saving and loading.
* **Screen filters.** None, Clean, CRT-Sharp and CRT-Soft in Options > Video, tuned against the game's own filters on Switch. The GamePad can have its own filter when it mirrors.
* **Reworked audio driver.** Fixes broken loops, pops and a possible hang.
* **Your Mii's name** in the main menu, accented characters included.
* **Sonic Mania Plus**, if you own it: Encore Mode, Mighty and Ray.
* **Data mods** from `sd:/RSDK/v5/mods/`.

## The GamePad screen

Touch the tabs at the top to switch between them.

| Tab | What it shows |
|---|---|
| **Game** | Zone, mode, characters and save slot. Time, score, rings and lives in the game's own HUD art (your team in Encore). The save's Chaos Emeralds and the item boxes you just opened. |
| **Achievements** | All 18 achievements with their unlock dates. You get a notice and a sound on the GamePad when you unlock one. |
| **Options** | GamePad mode (this screen, mirror or off), TV HUD (shown, auto or hidden), seven themes, camera (classic or ahead) and extras. Tap the **i** on an option to see what it does. |
| **Extras** | Immortal, air jump and a stage select that covers every stage, bonus stage and video. Turn on Extras in Options to show this tab. |

The text follows the game's language: English, French, Italian, German, Spanish or Japanese.

**GamePad modes:** the GamePad plays the sound only in Mirror; on the GamePad screen and in Off it stays on the TV. Press the **right stick** to switch between the GamePad screen and **Mirror**. **Off** is picked in **Options > GamePad** (on the GamePad screen or in the TV menu).

* **Mirror** shows the game on the GamePad for off-TV play, drawn at the GamePad's own 854x480 (the game's pixels twice over) rather than shrunk from the TV.
* **Off** turns the GamePad's display and speaker off. They come back on for the HOME menu and when you quit.
* From Mirror or Off, holding a finger still on the touch screen for one second also brings the GamePad screen back.

| Achievements | Options (Sonic theme) |
|---|---|
| ![Achievements tab](docs/screenshots/gamepad-achievements.png) | ![Options tab](docs/screenshots/gamepad-options.png) |
| **Stage select** | **Encore Mode** |
| ![Extras > Stages](docs/screenshots/gamepad-stages.png) | ![Game tab in Encore Mode](docs/screenshots/gamepad-encore.png) |

### On the TV

| Main menu (CRT filter, Mii name) | Encore Mode (Sonic Mania Plus) |
|---|---|
| ![Main menu with a CRT filter and the Mii's name](docs/screenshots/tv-main-menu.jpg) | ![Act clear in Encore Mode](docs/screenshots/tv-encore.jpg) |

## The TV menu

Press **−** (SELECT) during the game for a widescreen menu on the TV, worked with the buttons: **L / R** change the tab, the **d-pad** chooses, **A** changes, **B** or **−** go back to the game. The game stands still while it is open. It is a port of the pause menu of tinaut1986's Sonic Mania Vita port.

* **Tabs:** Game, Achievements, Options and Extras, as on the GamePad screen.
* **Three looks:** Classic (the GamePad screen's panels), Mania (the game's Options menu) and Pause (the game's pause menu, the game dimmed behind).
* **Options:** the look, the font (the game's own letters or the console's, on the GamePad screen too), GamePad mode, **GamePad filter** (the mirror's own filter, for example a CRT filter on the TV and clean pixels on the GamePad), camera, extras, an FPS counter in a corner of the TV, and the intro video.
* The menu's text is in English for now.

| Pause look: Options | Mania look: Options |
|---|---|
| ![The TV menu's Options tab in the Pause look](docs/screenshots/tv-menu-pause-options.jpg) | ![The TV menu's Options tab in the Mania look](docs/screenshots/tv-menu-mania-options.jpg) |
| **Pause look: Game** | **Classic look: Game** |
| ![The TV menu's Game tab in the Pause look, the game dimmed behind](docs/screenshots/tv-menu-pause-game.jpg) | ![The TV menu's Game tab in the Classic look](docs/screenshots/tv-menu-classic-game.jpg) |
| **Achievements** | **The game's letters on the GamePad screen** |
| ![The TV menu's Achievements tab](docs/screenshots/tv-menu-achievements.jpg) | ![The GamePad screen with the game's own font](docs/screenshots/gamepad-game-font.png) |

<sub>The FPS counter in the corner is the menu's Show FPS option.</sub>

### Screen filters

| Clean | CRT-Sharp |
|---|---|
| ![Options > Video with the Clean filter](docs/screenshots/tv-filter-clean.jpg) | ![Options > Video with the CRT-Sharp filter](docs/screenshots/tv-filter-crt-sharp.jpg) |

![Green Hill Zone with the CRT-Sharp filter](docs/screenshots/tv-crt-sharp.jpg)

## Installing

You need a Wii U with the [Aroma](https://aroma.foryour.cafe/) homebrew environment.

1. Copy `SonicMania.wuhb` to `sd:/wiiu/apps/SonicMania/`.
2. Copy `Data.rsdk` from your own copy of Sonic Mania (PC) to `sd:/RSDK/v5/Data.rsdk`.
3. Optional: copy [`Settings.ini`](wiiu/sd_card_data/RSDK/v5/Settings.ini) to `sd:/RSDK/v5/`. Set `dlcEnabled=y` there if you own Sonic Mania Plus.

The game keeps its saves and settings in `sd:/RSDK/v5/`. Updating to a new version keeps them.

### Settings.ini

| Setting | What it does |
|---|---|
| `dlcEnabled=y` | Turns on Sonic Mania Plus. |
| `username=` | The name in the main menu. Leave it empty to use your Mii's name. |
| `language=` | 0 English, 1 French, 2 Italian, 3 German, 4 Spanish, 5 Japanese. |

## Known limitations

* The screen filters are drawn without shaders, matched by eye and by measurement to the game's filters on Switch: no screen curvature or phosphor mask.
* Code mods (mods with a `LogicFile`) do not load on the Wii U. Data-only mods do.

## Building

You need [devkitPro](https://devkitpro.org/wiki/Getting_Started) with the `wiiu-dev` group, or Docker.

```sh
git clone --recursive https://github.com/vbarros22/Sonic-Mania-Decompilation-Wii-U.git
cd Sonic-Mania-Decompilation-Wii-U
docker run --rm -v "$PWD:/src" -w /src devkitpro/devkitppc bash -c \
  "cmake -B build wiiu -DCMAKE_BUILD_TYPE=Release --toolchain=\$DEVKITPRO/cmake/WiiU.cmake && cmake --build build"
```

The `.wuhb` ends up in `build/`. If your devkitPro install lacks libtheora for the Wii U, the [engine's Wii U notes](https://github.com/vbarros22/RSDKv5-Decompilation-Wii-U/tree/rsdkv5-wiiu-updated/dependencies/wiiu) and [the CI workflow](.github/workflows/wiiu.yml) show how to build it.

Every push is built by GitHub Actions. A tag named `wiiu-*` creates a draft release with the build attached.

### Repositories

| Repository | What it holds |
|---|---|
| [Sonic-Mania-Decompilation-Wii-U](https://github.com/vbarros22/Sonic-Mania-Decompilation-Wii-U) (this one) | The game code and the Wii U app (icons, metadata, CI) |
| [RSDKv5-Decompilation-Wii-U](https://github.com/vbarros22/RSDKv5-Decompilation-Wii-U) | The engine, with the Wii U parts and the GamePad screen (`RSDKv5/RSDK/Dev/WiiU`) |
| [SDL](https://github.com/vbarros22/SDL) (branch `wiiu-wut-compat`) | SDL2 for the Wii U, with the fixes the GamePad screen needs |

## How this port is made

This port is developed with AI: the code changes, fixes and documentation are written with [Claude](https://claude.ai) (Anthropic), working on the decompilation's code. They are directed and tested by [vbarros22](https://github.com/vbarros22) on a real Wii U before each release, and the screenshots above come from that hardware.

Found something wrong? [Open an issue](https://github.com/vbarros22/Sonic-Mania-Decompilation-Wii-U/issues/new/choose), with photos of the TV and the GamePad if it shows on screen.

## Credits

The decompilation and the original code are not ours. This port stands on the work of:

* **[Rubberduckycooly](https://github.com/Rubberduckycooly), chuliRMG and the RSDKModding team**, for the Sonic Mania and RSDKv5 decompilations.
* **[Clownacy](https://github.com/Clownacy)**, for the first Wii U port.
* **[tinaut1986](https://github.com/tinaut1986)**, for the [Sonic Mania 3DS and Vita ports](https://github.com/tinaut1986/RSDKv5-Decompilation): the 3DS bottom screen became the GamePad screen, the Vita pause menu became the TV menu.
* **[GaryOderNichts](https://github.com/GaryOderNichts) and [devkitPro](https://github.com/devkitPro)**, for SDL2 on the Wii U and the toolchain.
* **SEGA, Headcannon and Evening Star**, for Sonic Mania.

Wii U port maintained by [vbarros22](https://github.com/vbarros22).

## License

The code follows the [Sonic Mania Decompilation license](LICENSE.md): no commercial use, and every copy must keep the license and credit the original authors.

**Support the official release.** This project needs the assets of a copy you own: [Steam](https://store.steampowered.com/app/584400/Sonic_Mania/), [Epic Games Store](https://www.epicgames.com/store/en-US/p/sonic-mania), [Nintendo eShop](https://www.nintendo.com/games/detail/sonic-mania-switch/), [PlayStation Store](https://store.playstation.com/en-us/product/UP0177-CUSA07023_00-SONICMANIA000000) or [Xbox Store](https://www.xbox.com/en-US/games/store/sonic-mania/BXH46NQT9W4Q/0001). The Netflix Games version is not supported. Do not use this project to pirate Sonic Mania.

Sonic Mania is a trademark of SEGA. This is a fan project, not affiliated with or endorsed by SEGA.
