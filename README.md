<div align="center">

<a href="docs/banner.png"><img src="docs/banner.png" alt="StereoShutter — 3D games, films and photos on OLED and 3D Vision monitors, with HDR and LightBoost" width="100%"></a>

<h1>StereoShutter — 3D gaming, video and photos</h1>

**Geometric 3D games, 3D films, Blu-ray 3D and 3D photos.<br>NVIDIA 3D Vision and supported Samsung TV glasses (experimental), OLED with HDR, LightBoost and NVIDIA Surround.**

[![Manager](https://img.shields.io/badge/Manager-0.1.175-2ea44f)](MANAGER_RELEASE_NOTES.md)
[![StereoShutter](https://img.shields.io/badge/StereoShutter-0.18.111.228-2ea44f)](RELEASE_NOTES.md)
[![Player](https://img.shields.io/badge/Player-1.0.4-2ea44f)](docs/STEREOSHUTTER_GUIDE.md#stereoshutter-player)
[![Photos](https://img.shields.io/badge/Photos-1.0.4-2ea44f)](docs/STEREOSHUTTER_GUIDE.md#stereoshutter-photos)

[![Latest release](https://img.shields.io/github/v/release/murdavs/StereoShutter?label=release&color=2ea44f)](https://github.com/murdavs/StereoShutter/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/murdavs/StereoShutter/total?color=2ea44f)](https://github.com/murdavs/StereoShutter/releases)
![Windows](https://img.shields.io/badge/Windows-10%20%7C%2011-31363B?logo=windows&logoColor=76B900)
![GPU](https://img.shields.io/badge/GPU-NVIDIA-76B900?logo=nvidia&logoColor=white)
![OLED](https://img.shields.io/badge/OLED-240%20%2F%20360%20Hz-76B900)
![HDR](https://img.shields.io/badge/HDR-scRGB%20%C2%B7%20HDR10-76B900)
![3D Vision](https://img.shields.io/badge/3D%20Vision-LightBoost%20%C2%B7%20Surround-76B900)
![Licence](https://img.shields.io/badge/licence-freeware-31363B)

### [⬇️ Download StereoShutter Manager 0.1.175](https://github.com/murdavs/StereoShutter/releases/download/manager-v0.1.175/StereoShutterManager.zip)

**Recommended:** find your games, install compatible 3D fixes and configure your display from one free application.

[⬇️ Standalone StereoShutter 0.18.111.228](https://github.com/murdavs/StereoShutter/releases/latest/download/StereoShutter.zip) · [Release details](https://github.com/murdavs/StereoShutter/releases/latest) · [What’s new](WHATS_NEW.md) · [Changelog](CHANGELOG.md)

[🌐 Website](https://www.stereoshutter.com) · <a href="https://discord.gg/J6dgWXhAPy"><img src="docs/icons/discord.svg" height="18" alt=""> Discord community</a> · [▶ YouTube](https://www.youtube.com/@stereoshutter) · <a href="https://ko-fi.com/stereoshutter"><img src="docs/icons/kofi.png" height="18" alt=""> Support on Ko-fi</a>

</div>

**New here? Start with the Manager.** One download takes you from choosing a game to seeing the first 3D image on your own display. The [illustrated setup guide in English](https://www.stereoshutter.com/guide/) and [guía en español](https://www.stereoshutter.com/es/guide/) show the choices on screen.

**Choose Standalone** for manual integration or to run **Player 1.0.4** and **Photos 1.0.4** directly. It includes the Public presenter, both geo-11 hosts, glasses setup, LightBoost and Surround tools, Feedback and the illustrated manuals. The package version is **0.18.111.228**. Its game executable reports **RC20 (0.18.111.220)**.

**New in the Manager** · With NVIDIA 3D Vision, we improved how LightBoost turns on and off and fixed the eye order in Cyberpunk 2077. We fixed access to NVIDIA glasses calibration on compatible TVs and clarified USB emitter messages. We improved Cyberpunk 2077 diagnostic reports for all glasses. StereoShutter now checks GPU usage by other apps only at startup. **Steri (beta)** is available to members on the **Beta tier and above**.

**Standalone Public** · With shutter glasses, the new default timing helps keep 60 or 90 stereo pairs per second when a frame arrives late, reducing drops to 30 or 45.

**Multi-monitor setups** · StereoShutter restores your desktop layout if the same monitors change position when entering or leaving NVIDIA 3D Vision. For three certified screens, the Manager now guides you through NVIDIA Surround and shows when LightBoost needs preparation. [See the three-screen setup](https://www.stereoshutter.com/guide/#surround).

The Manager ZIP includes StereoShutter Public 0.18.111.233 and the English and Spanish PDF manuals for 0.18.111.230. · [Download checksums](https://github.com/murdavs/StereoShutter/releases/latest/download/SHA256SUMS.txt)

[🧩 Get started](#get-started-with-manager) · [Applications](#what-each-application-does) · [🕶️ Your display](#your-display-and-glasses) · [🎮 Games](#games-and-fixes) · [☀️ HDR, films and photos](#hdr-films-and-photos) · [📖 Manuals](#manuals-and-help)

**Detailed guides:** [Tools](docs/STEREOSHUTTER_GUIDE.md#the-tools) · [Display modes](docs/STEREOSHUTTER_GUIDE.md#display-modes) · [Stability](docs/STEREOSHUTTER_GUIDE.md#game-pacing-and-automatic-stability) · [Samsung glasses](docs/STEREOSHUTTER_GUIDE.md#samsung-ssg-5100gb-glasses) · [Multiplayer safety](docs/STEREOSHUTTER_GUIDE.md#multiplayer-and-anti-cheat) · [Reporting a problem](docs/STEREOSHUTTER_GUIDE.md#reporting-a-problem) · [FAQ](docs/STEREOSHUTTER_GUIDE.md#faq) · [Credits](docs/STEREOSHUTTER_GUIDE.md#acknowledgements)

## What each application does

| Product | What it does |
|---|---|
| **StereoShutter Manager** | Finds games, installs and updates compatible fixes, manages backups, configures supported outputs and glasses, and opens Player and Photos. The Manager is free. |
| **StereoShutter Engine** | Renders a separate view for each eye in supported DirectX 9 and DirectX 12 games. The Manager installs the engine version required by the game's fix. |
| <img src="docs/icons/stereoshutter.png" width="32" alt=""><br>**StereoShutter** | Displays the left and right views and synchronizes supported shutter glasses. It works with current NVIDIA graphics drivers without the discontinued 3D Vision graphics driver. |
| <img src="docs/icons/player.png" width="32" alt=""> <img src="docs/icons/photos.png" width="32" alt=""><br>**Player and Photos** | Play stereoscopic video and view stereoscopic photos through supported glasses. Included in the standalone ZIP and available through Manager. |

A game needs a compatible fix that supplies its stereoscopic views.
StereoShutter does not turn arbitrary 2D games into geometric 3D.
Fixes download separately; neither application ZIP contains your games or a collection of fixes.

<a id="stereoshutter-manager"></a>

## Get started with Manager

1. **Download and extract** `StereoShutterManager.zip` to a writable folder.
   Run `StereoShutterManager.exe` on Windows 10 or 11, 64-bit.
2. **Choose a game** in the **3D setup guide**, which opens on first launch. If the game is missing, choose **Check Steam** or **Add game (.exe)** and select its executable. Close the game before installing its fix and check the author's instructions for your edition.
3. **Choose the picture of your screen or headset, then the output.** The guide shows which glasses, emitter or adapter your setup needs. Use **Back** to change the equipment while keeping your game selected.
4. **Check synchronization if you use shutter glasses.** The Manager recognizes a verified factory timing on a certified NVIDIA monitor or a valid saved profile. If synchronization is missing, choose **Synchronize my glasses** and follow the bars on screen.
5. **Save and play.** Choose **Use for this game only** or **Set as default for all games**. The default applies to compatible games and respects per-game choices. Choose **Start game** when setup is ready.

To revisit the tutorial, open **Library → My games → 3D setup guide**. You can also reach it through **Settings → 3D setup guide → Open tutorial**.

Manager downloads required components when requested. Keep its folder together;
do not mix files from different application versions.

**Free features need no subscription.** Public fixes, general glasses configuration, Player and Photos
can be used without signing in. An account is used for eligible early-access content and member features.

[Manager 0.1.175 notes](MANAGER_RELEASE_NOTES.md) · [Detailed Manager workflow](docs/STEREOSHUTTER_GUIDE.md#stereoshutter-manager)

### Your library, across stores

Manager detects installed games from **Steam, Epic Games, GOG, Ubisoft Connect, EA App,
Xbox PC, Battle.net, HoYoPlay, PURPLE and Gaijin** using local installation records.
You can also select a game executable manually.

In **Library → My games**, open **My library** and choose **3D available** to see installed games with an available fix. Choose **Installed on this PC** to include other detected games. Use **Discover 3D games** to explore the catalogue before installing a game.

For a supported game, open its page and choose **Add 3D**. The Manager downloads the matching fix and components. If you need a manual ZIP, open **Discover 3D games → ⋯ → Download ZIP for manual installation…**. This option appears only for eligible public releases.

Detection does not guarantee that a game has a compatible 3D fix.
Xbox PC detection covers supported accessible installations, not cloud games or every Microsoft Store package.

## Your display and glasses

Choose the output first: shutter glasses, a 3D TV and a glasses-free display have different requirements.

| Setup | What you need |
|---|---|
| **NVIDIA 3D Vision on a compatible TV or display** | 3D Vision 1 or 2 glasses and the external NVIDIA USB emitter with its official driver. Outside NVIDIA’s timing table, select **99–185 Hz** or **198–555 Hz** in Windows. Check [panel response and strobing](docs/STEREOSHUTTER_GUIDE.md#monitors) before choosing a display. |
| **Certified 3D Vision monitor** | NVIDIA glasses and emitter, using the monitor’s supported timings. LightBoost and NVIDIA Surround have their own preparation. Select a resolution and refresh rate in NVIDIA’s timing table. |
| **Samsung TV glasses (experimental)** | **SSG-5100GB**, a **TP-Link UB500** with its official TP-Link driver, and OLED at **240 or 360 Hz**. No NVIDIA emitter. Other glasses and adapters are not covered by this release. |
| **3D TV or projector** | A compatible Engine fix with SBS or Top-Bottom. Enable the display’s matching 3D mode and use its own glasses. No NVIDIA emitter or 240 Hz requirement for this route. |
| **Leia SR** | A supported display, its manufacturer software and a compatible Engine fix. Follow that fix’s panel-resolution and output instructions. |
| **VR and other displays** | Katanga, SBS, anaglyph, row-interleaved or checkerboard where supported by the fix and receiving application. Katanga does not turn a game into native head-tracked VR. |

On a compatible TV below 240 Hz in one-refresh-per-eye mode (99–185 Hz),
StereoShutter does not insert black frames. If the TV is not using black
frame insertion (BFI), you may see double images (ghosting). The Manager
cannot read the TV’s BFI setting. The reminder in **Glasses** is informational.
You can still save your settings, calibrate the glasses and play.

If Windows reports **code 10** for the NVIDIA emitter, unplug it,
reconnect it and select **Check USB again** in the Manager.
See [the setup guide](docs/STEREOSHUTTER_GUIDE.md#nvidia-emitter-in-the-manager).

The shutter-glasses route requires a supported NVIDIA GPU and its graphics driver.
The game and fix determine the GPU features needed for other outputs.

### Refresh rate, brightness and calibration

- **120 Hz with NVIDIA glasses outside the timing table** gives 60 stereo cycles
  per second. Each eye gets one refresh. Enable the display’s own strobing
  to reduce ghosting.
- **240 Hz:** 60 stereo cycles per second; each eye gets an image and a black refresh.
- **360 Hz at 60 cycles:** each eye’s image is held for two refreshes, then black,
  giving more room for brightness when the glasses are calibrated.
- **360 Hz at 90 cycles:** available with NVIDIA 3D Vision for smoother motion.
  Samsung’s offered 240 and 360 Hz modes both use 60 cycles per second.
- Additional NVIDIA modes, including 300 Hz and 371–555 Hz, are listed in the
  [display-mode guide](docs/STEREOSHUTTER_GUIDE.md#display-modes).
  Modes listed as untested remain untested on physical monitors.

A stereo cycle contains a left and a right view. Output capacity is not a promise
of game FPS: performance depends on the game, GPU and graphics settings.
Save calibration for the monitor and mode you use. With the test bars, the other eye’s bar
should stay faint, not white; do not try to make it disappear completely.

[Monitor requirements](docs/STEREOSHUTTER_GUIDE.md#monitors) · [Samsung setup](docs/STEREOSHUTTER_GUIDE.md#samsung-ssg-5100gb-glasses) · [LightBoost and Surround](docs/STEREOSHUTTER_GUIDE.md#lightboost-in-nvidia-surround)

## Games and fixes

### Our DirectX 9 fixes

Open the game's page in **Library** to see whether its edition has a compatible StereoShutter Engine fix. Each fix specifies its own engine, shaders, controls and supported outputs. The Manager fetches the matching components, shows the author's instructions and credits, and installs them in the game's folder. Public releases are available while signed out.

### Our DirectX 12 fixes

**StereoShutter Engine** renders a separate geometric perspective for each eye.
We develop and test its fixes game by game, focusing on modern AAA titles,
including their effects, menus and interface depth.

Ray tracing, DLSS Super Resolution and DLSS Frame Generation work in supported games
and fixes. We recommend keeping hardware-accelerated GPU scheduling (HAGS) on in Windows. DLSS Frame Generation requires it. Restart Windows if you change HAGS.
Not every title or graphics option has the same support.

- **[Cyberpunk 2077 (DirectX 12)](docs/CYBERPUNK_2077.md)** supports native stereo 3D on Steam and GOG. Open the game in 2D once, save your settings and quit. Select **Add 3D** in the Manager to install the free fix. [Guía en español](docs/CYBERPUNK_2077_ES.md)
- **The Witcher 3: Wild Hunt (DirectX 12)** is available free in the Manager. Version **0.1.16** adds optional AutoDepth for close-ups.
- The 3D fix for **[Marvel’s Guardians of the Galaxy (DirectX 12)](https://www.stereoshutter.com/games/guardians-of-the-galaxy/)** is free in StereoShutter Manager. No account or subscription is required. You need your own copy of the game on Steam or the Epic Games Store. [Watch in HSBS](https://youtu.be/o5SOav5gt_o) · [Watch in red/cyan anaglyph](https://youtu.be/JpB91iLjDSk) · 4K at 60 FPS.
- **Star Wars Outlaws** is in development.

Game-fix releases and updates are independent of the application versions.
A preview video does not mean a fix is available to download.

### Community geo-11 fixes

Manager also installs compatible **DirectX 11 geo-11 fixes published on [HelixMod](https://helixmod.blogspot.com/search/label/geo-11)**.
These are the work of their respective authors. Instructions, credits and donation links are preserved.

**We do not sell HelixMod fixes.** They are not part of our subscription early access.
For manual installation, install the geo-11 fix first, then connect StereoShutter with
`StereoShutter_geo-11_Setup.exe`. Both 64-bit and supported 32-bit geo-11 games are covered by this release.

[Manual installation and supported fixes](docs/STEREOSHUTTER_GUIDE.md#games)

## HDR, films and photos

StereoShutter recognizes compatible native HDR10 and scRGB game images.
On a supported HDR display and output, it also offers SDR-to-HDR output with adjustable brightness,
contrast and colour. Use SDR for legacy LightBoost and NVIDIA Surround setups.

- **Player 1.0.4:** SBS and Top-Bottom videos, unencrypted Blu-ray 3D and compatible browser-video capture.
  Requires **VLC 3, 64-bit**, installed separately; VLC 4 is not supported.
- **Photos 1.0.4:** MPO camera photos, JPS, SBS and Top-Bottom pictures, slideshow, zoom and depth controls.
- **Game photos:** `Ctrl+Alt+P` saves stereoscopic screenshots in SBS, HDR or red-cyan anaglyph formats.
  These are photographs, not video recording.

[HDR guide](docs/STEREOSHUTTER_GUIDE.md#hdr-input-and-output) · [Player](docs/STEREOSHUTTER_GUIDE.md#stereoshutter-player) · [Photos](docs/STEREOSHUTTER_GUIDE.md#stereoshutter-photos)

## Free software, independent development

**Manager, StereoShutter Public, Player, Photos and public game fixes are free.** You need your own compatible copy of the game. Early-access releases appear in the Manager according to your membership. In supported games with StereoShutter output, Beta and higher can request the experimental DLSS 5 test library through the Discord **Beta Builds** channel. Priority and VIP also have access to 3D video recording. The public download includes stereo viewing and 3D photos.

Community support funds development, tools, hardware and the time needed to test complete games.
Beta and Priority members can vote on upcoming Engine fixes; membership does not guarantee
that a particular game will be released on a particular date.

[Support on Ko-fi](https://ko-fi.com/stereoshutter) · [Follow development on Discord](https://discord.gg/J6dgWXhAPy)

## Manual installation and updates

| What you want to update | Where to go |
|---|---|
| The Manager itself | Open the Manager. It checks in the background. When the update is ready, save your work and choose **Restart and update**. |
| Installed game fixes | In the Library, choose **Review updates** when updates are listed, or **Update all fixes** to check your installations. You can also update a single game from its page. |
| Only StereoShutter in one game | With the game closed, open **Library → game → 3D components**, select StereoShutter and choose **Update in this game** when offered. This preserves the game's fix, shaders, saved settings and glasses profile. |

Choose the standalone package to configure StereoShutter manually
or use Player and Photos independently of Manager.

When updating a game installation, close the game and update **StereoShutter.exe and its host DLLs together**
from the same download. This release uses `StereoShutter_host.dll` and `StereoShutter_host32.dll` 0.18.32;
the host DLLs from 0.18.83 are not compatible. Preserve the game’s `StereoShutter.ini` and your calibration.

With Windows hardware-accelerated GPU scheduling (HAGS) enabled, the game's **Graphics card priority (HAGS)** setting controls whether StereoShutter requests administrator permission for its scheduling helper. Keep the setting recommended by the fix unless you need to change it.

**Three certified NVIDIA 3D Vision monitors:** If your Surround group already shows 3D across all three screens, you can play. If you need to set up the group or prepare LightBoost, follow [the Manager walkthrough](https://www.stereoshutter.com/guide/#surround) or [the standalone walkthrough](https://www.stereoshutter.com/guide/#surround-standalone). The current presenter restores desktop positions when it can identify the same monitors after entering or leaving 3D Vision.

[Full standalone installation guide](docs/STEREOSHUTTER_GUIDE.md#quick-start) · [All changes](CHANGELOG.md)

## Manuals and help

| Guide | English | Español |
|---|---|---|
| StereoShutter Standalone | [PDF](docs/StereoShutter_Manual_EN.pdf) | [PDF](docs/StereoShutter_Manual_ES.pdf) |
| Player | [PDF](docs/StereoShutter_Player_Manual_EN.pdf) | [PDF](docs/StereoShutter_Player_Manual_ES.pdf) |
| Photos | [PDF](docs/StereoShutter_Photos_Manual_EN.pdf) | [PDF](docs/StereoShutter_Photos_Manual_ES.pdf) |
| Manager setup | [Illustrated guide](https://www.stereoshutter.com/guide/) | [Guía ilustrada](https://www.stereoshutter.com/es/guide/) |

The [detailed technical guide](docs/STEREOSHUTTER_GUIDE.md) retains full setup steps,
keyboard shortcuts, monitor modes, troubleshooting and standalone tools.

For support, include the game, fix version, GPU, monitor and output mode.
For a game, open **Library → game → Troubleshoot a problem**, follow the recording steps and review the report before sharing. Standalone users can run **StereoShutter_Feedback.exe** from its folder.
Send full logs privately; do not post account or device information in public channels.

[Discord](https://discord.gg/J6dgWXhAPy) · [info@stereoshutter.com](mailto:info@stereoshutter.com)

**Multiplayer and anti-cheat:** injected fixes can be blocked or lead to account sanctions.
Use only modes permitted by the game and read [the safety guidance](docs/STEREOSHUTTER_GUIDE.md#multiplayer-and-anti-cheat).

Applications are unsigned. Use this repository’s Releases and check the published SHA-256.
Do not disable Windows or antivirus protections to bypass a warning.

© 2026 murdavs. Freeware, not open source. Each package includes its licence and third-party notices.
Game fixes retain their authors’ terms. Independent of NVIDIA, Samsung and game publishers.


