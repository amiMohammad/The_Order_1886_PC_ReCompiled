# The Order: 1886 for Windows — TOport

[![Downloads](https://img.shields.io/github/downloads/IgorAugustoHH/The-Order-1886-PC-Port/total?label=downloads&color=c9a227)](https://github.com/IgorAugustoHH/The-Order-1886-PC-Port/releases) [![Listed on PlayPorted](https://playported.com/badge.svg)](https://playported.com/ports/486-the-order-1886/)

**The first PC port of The Order: 1886, and the one behind most of the bug fixes so far, now widely
used by other projects. It runs natively on Windows 10/11: the PS4's original cinematic camera,
NVIDIA DLSS, up to 4K at 120 FPS, 21:9 ultrawide, 23 languages and its own launcher.*

The game runs directly on the PC's processor, without CPU emulation. The only differences between PS4 and PC are translated: the Sony system functions and the GPU, whose commands and shaders become Vulkan. No emulator window, no configuration scripts: you point to your game folder and click PLAY.

**Current version: [v0.2.0](https://github.com/IgorAugustoHH/The-Order-1886-PC-Port/releases/tag/v0.2.0)  (pre-release): AMD, Intel, FSR 4 and the new menu. NVIDIA card? [v0.1.7](https://github.com/IgorAugustoHH/The-Order-1886-PC-Port/releases/tag/v0.1.7) remains the most stable.** ·
**[⬇ Download the latest version](https://github.com/IgorAugustoHH/The-Order-1886-PC-Port/releases/latest)** ·
**⭐ Liked it? Leave a star at the top of the page, this helps the project to be found.**

## v0.2.0: Christmas update
[![TOport v0.2.0 no YouTube / TOport v0.2.0 on YouTube](https://img.youtube.com/vi/p8O36HFa1lY/maxresdefault.jpg)](https://www.youtube.com/watch?v=p8O36HFa1lY)

*AMD and Intel playable, AMD FSR 4 and a new Longshot-style menu, on AMD under Linux at 120 FPS. Click to watch on YouTube.*

## 🎄 300 stars: thank you!
*Every issue, log, and video you sent became a fix. v0.2.0 is the end-of-year gift: AMD, Intel, Linux, FSR 4, and a new menu.*

## Performance on AMD
![TOport a 120 FPS numa AMD Radeon / TOport at 120 FPS on an AMD Radeon](docs/screenshots/amd-linux/docas-guindastes.jpg)

*Linux Mint 22.3, AMD Ryzen 7 7800X3D and AMD Radeon (Vulkan, Mesa RADV), 120 FPS limit:
counter in the top-right corner.*

| | |
|---|---|
| ![No topo do Agamemnon / On top of the Agamemnon](docs/screenshots/amd-linux/dirigivel-topo.jpg) | ![Sunset at the docks](docs/screenshots/amd-linux/por-do-sol-docas.jpg) |
| ![Ascensão do Agamemnon / Rise of the Agamemnon](docs/screenshots/amd-linux/agamemnon-cutscene.jpg) | ![Cutscene at 120 FPS](docs/screenshots/amd-linux/cutscene-cavaleiros.jpg) |


> **No game files are included. You need your own dump of The Order: 1886 (CUSA00785), from a copy you legally
> own, with update 1.02 applied (game version 01.02 ). TOport checks the version and rejects others. The European
> version (CUSA00076) and other 01.02 editions are accepted in experimental mode.

## Resources
- **PS4 Original Mode: the 2.40:1 cinematic camera with native black bars, just like on the console, and stable global illumination. There are also 16:9 fullscreen options.
- **NVIDIA DLSS instead of the game's own temporal resolution: DLAA, Quality, Balanced, Performance, and Ultra Performance.
- **Up to 120 FPS: limit of 30/60/90/120 in the launcher, in the menu, or with F9 during gameplay.
- **Fast loading: textures and lighting arrive much faster, without losing any part of the scene.
- **Shader preloading: upon opening, the game automatically loads shaders from previous sessions.
- **The PS4 system supports 23 languages , with Brazilian Portuguese as the default.
- **In-game menu with Insert (keyboard): change DLSS, resolution, frame rate, and language without exiting the game.
- **Free camera in cutscenes (photo mode).
- PlayStation or Xbox controller, or keyboard and mouse in shooter style, that work together with the controller (see [Controles](#controles--controls)).

## Controls
Keyboard and mouse act as PS4 pad buttons, so on-screen prompts show the pad icons.

| PS4 controller / PS4 pad | Keyboard & mouse |
|---|---|
| Left analog stick (walk) / Left stick (move) | **W A S D** |
| Right analog stick (camera) | **Mouse** or **Arrow keys** |
| L2 (aim) | **Right click** |
| R2 (shoot) | **Left click** |
| L3 (running / sprinting) | **Left Shift** |
| ✕ | **Space** or **E** |
| ◯ | **Left Ctrl** or **C** |
| ▢ | **R** |
| △ | **Q**, **1** or **2** |
| L1 | **4** or **mouse back button** |
| R1 | **G** or **mouse forward button** |
| R3 | **V** or **middle click** |
| Direcional / D-pad ↑ ↓ ← → | **I K J L** |
| Touchpad (left / right) | **Tab** / **Backspace** |
| Options (pause) | **Esc** or **Enter** |

**TOport shortcuts / TOport hotkeys: Insert opens the TOport menu (DLSS, resolution, frame limit and language) · F9 toggles the 30/60/90/120 FPS limit.

*In free-look mode, the mouse rotates according to the distance you move it, with a small threshold to start and reverse the rotation; when aiming, the response is direct.*

## Performance
| PC Config | Settings | Result |
|---|---|---|
| **RTX 5090 · Ryzen 9 9950X3D** | 4K, DLSS, 120/120 cap limit | **120 FPS**, GPU at ~35–50% / ~35–50% GPU load |
| RTX 2060 6 GB · i5-10400F · 16 GB | 1080p, Original + DLSS Performance | up to ~80 FPS |
| RTX 2060 6 GB · i5-10400F · 16 GB | 1080p, Original + DLSS Quality | ~40–45 FPS |

*Want your PC featured here? Send a recording on Discord or in an issue.*

## Talking about us
Creators who showed TOport. Thank you for spreading the word!

- **Bang4BuckPC Gamer:** TOport at 4K with DLSS on an RTX 5090 and Ryzen 9 9950X3D; the performance captures on this page come from this video. [Assistir no YouTube](https://www.youtube.com/watch?v=hSzv7SaiaKk).

*Did you make a video or review of TOport? Let us know on Discord or in an issue and we'll add it here.*

## Requirements
- **The Order: 1886 (CUSA00785) updated to version 01.02** : the base game dump with patch 1.02 already merged. The executable fixes only work in this version. Other 01.02 editions (European CUSA00076, CUSA00035, CUSA00070, CUSA00100, CUSA00670): experimental.
- Windows 10 or 11, 64-bit.
- GPU with Vulkan 1.3 and 6 GB of VRAM. DLSS requires NVIDIA RTX.
- **NVIDIA GTX 16 or newer** (GTX 1650/1660, RTX). A série **GTX 10 (1050/1060/1070/1080) ainda
  não é suportada**: a cena aparece como silhuetas pretas ([#28](https://github.com/IgorAugustoHH/The-Order-1886-PC-Port/issues/28)).
  / **NVIDIA GTX 16 or newer** (GTX 1650/1660, RTX). The GTX 10 series ( 1050/1060/1070/1080) is not yet supported : the scene appears as black silhouettes (#28).
- 16 GB of RAM and a 6-core CPU.
- **Windows paging file on an SSD/NVMe.** On a mechanical HDD, the game stutters when RAM usage is low.

## How to play
1. Download `TOport-Windows.zip` from **[Releases](https://github.com/IgorAugustoHH/The-Order-1886-PC-Port/releases/latest)**.
2. Extract to any folder (preferably on an SSD).
3. Open **`TOport.exe`**.
4. In **Game and Language**, select the folder containing your **01.02** dump (the one with `eboot.bin`). The launcher will display "✓ CUSA00785 · version 01.02" when it's correct.
5. Click on **PLAY**.

Nothing else to install. The first time it prepares the game and compiles the shaders while you play; from the second time onwards everything runs much smoother.

## Known problems
- Some areas still have flickering lights.
- Black dots on the faces of some characters (corrected in those already mapped).
- A cutscene with synchronization issues that needs reviewing.
- Output in 1440p/4K and ultrawide 21:9 are still experimental (there is a known artifact in the menu above 1080p).

All chapters are currently being tested; each new version includes more fixes.

## Problems and feedback
Open an [issue](https://github.com/IgorAugustoHH/The-Order-1886-PC-Port/issues) with:
- the file **`last_run.log`** in the TOport folder;
- Your video card, driver, and how much RAM you have;
- Where it happened (chapter and scene) and, if possible, a screenshot.

**Não peça nem compartilhe arquivos do jogo nas issues.**

## Compile (Windows)
1. MSYS2 with the CLANG64 environment and the packages listed in `packaging/windows/README.md`.
2. `bash build.sh` (with `MSYS2_ROOT` pointing to MSYS2, if it is not in `C:\msys64`).
3. `bash packaging/windows/package_toport.sh` generates `dist/TOport/` and `dist/TOport-Windows.zip`.
   For development: `BB_GAME_DIR=<pasta do CUSA00785> python run.py`.

## Legal notice
- This is a non-profit fan project, **with no connection to, approval from, or sponsorship** from Sony Interactive Entertainment, Ready at Dawn Studios, or NVIDIA.
- "PlayStation," "PS4," and their respective logos are trademarks of Sony Interactive Entertainment Inc. "The Order: 1886" is a trademark of Sony Interactive Entertainment LLC. All other trademarks are the property of their respective owners.
- **No game files are distributed** : neither executable, nor data, nor shaders, nor artwork extracted from the disc. The images in the launcher and this README are screenshots of TOport running, some taken from creator videos, credited to Falando de nós . The shader cache is generated on each player's machine.
- This repository neither contains nor teaches how to bypass copy protection.
- The software is provided "as is," without warranties. Use at your own risk.

## License
GPL-2.0-or-later, inherited from BBPort and shadPS4. Third-party libraries: see
[`README.bbport.md`](README.bbport.md). DLSS follows the NVIDIA license included in the package (`licenses/NVIDIA-DLSS-LICENSE.txt`).

---

## Acknowledgments
O TOport só existe porque outras pessoas abriram o caminho e publicaram o seu trabalho. Obrigado a:

- **[BBPort / Bloodborne for Windows](https://github.com/Supermedo/bloodborne_pc)**, by
  **deadinside28** (Linux) and **Supermedo** (Windows): the entire base of this port, from the native loader to the launcher and the game menu.
- **[shadPS4](https://github.com/shadps4-emu/shadPS4)** and its entire team: the Vulkan video core and the shader recompiler. The notes on The Order in [PR #4798](https://github.com/shadps4-emu/shadPS4/pull/4798) helped in the investigation of the shadows.
- **illusion0001**, because of the [patches for The Order](https://github.com/illusion0001/PS4-PS5-Game-Patch)
  that showed where the resolution and aspect ratio of the game's camera are located.
- **[mfrafael](https://github.com/mfrafael)**, based on the experimental output at 1440p/4K with DLSS and FSR 3.1.
- **[JulioCacko](https://github.com/JulioCacko/The-Order-1886_pc)**, due to the limit on indexes in indirect draws that prevents the image from freezing.
- **Ready at Dawn**, for creating The Order: 1886 and for the SIGGRAPH 2015 talk on the renderer, which guided the integration of DLSS.
- **NVIDIA**, via DLSS.
- Projects consulted, with ideas tested here:
  [ShadowOfTheColossus-PC](https://github.com/AjncSystem/ShadowOfTheColossus-PC) (**AjncSystem**), the **HayatoG** ports, and [bbhost](https://github.com/droogie/bbhost) (**droogie**).
- The **assistant (Codex)**, for face corrections, particles, aiming and for the menu in Portuguese.
