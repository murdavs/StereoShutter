# StereoShutter Manager 0.1.175

[Download Manager](https://github.com/murdavs/StereoShutter/releases/download/manager-v0.1.175/StereoShutterManager.zip) · [Release assets](https://github.com/murdavs/StereoShutter/releases/latest)

Manager is a free Windows 10/11 x64 application for finding installed games, managing compatible
stereoscopic fixes, configuring supported 3D outputs and opening StereoShutter Player and Photos.
The portable ZIP includes the public RC20 glasses setup tool and the English and Spanish manuals.
Game components update separately. For a compatible game, open **Components and updates** on its page to check for updates.

## What changed in 0.1.175

- With NVIDIA 3D Vision, we improved how LightBoost turns on and off and fixed the eye order in Cyberpunk 2077.
- We fixed access to NVIDIA glasses calibration on compatible TVs and clarified USB emitter messages.
- We improved Cyberpunk 2077 diagnostic reports for all glasses. StereoShutter now checks GPU usage by other apps only at startup.

## What changed in 0.1.174

- We improved LightBoost brightness during play and how the monitor settings are restored when you exit.
- We fixed display detection and saving in Glasses and added a warning when G-SYNC interferes with 3D Vision.
- We reduced the Manager’s GPU usage when starting Cyberpunk 2077 and prevented warnings about brief usage spikes.

## What changed in 0.1.173

- We fixed LightBoost activation in Cyberpunk 2077 and added alerts for 3D Vision monitors.
- We improved Samsung glasses synchronization and fixed refresh rate selection on OLED displays.
- You can now include a reply email address when submitting a diagnostic report.

## What changed in 0.1.172

- You can now choose any patch version available to you in the catalogue, including an earlier one.
- We improved Samsung 3D output, weapon settings and screen resolution restoration after exiting Cyberpunk 2077.
- We fixed errors when updating and recovering 3D patch installations.

## What changed in 0.1.171.1

- Updated the HDR options for Cyberpunk 2077.
- The Manager preserves manual changes to engine.ini and warns you if the 3D output or resolution changes while you edit these settings.
- Fixed an issue that prevented Manager settings from being saved after closing Cyberpunk 2077.

## What changed in 0.1.171

- In Cyberpunk 2077, we improved Samsung Odyssey 3D compatibility and added Frame Generation settings, plus picture and HDR brightness controls for 3D glasses.
- When you play with NVIDIA glasses, the Manager detects if stereoscopic 3D is enabled in the driver and offers to turn it off to avoid conflicts.

## What changed in 0.1.170

- You can now play Cyberpunk 2077 in 3D for free without an account. You can choose the resolution per eye and adjust frame generation in the Manager.

## What changed in 0.1.169.2

- Fixed issues installing 3D in Cyberpunk 2077 and starting some DirectX 11 games.

## What changed in 0.1.169.1

- Accessibility improvements and minor fixes.

## What changed in 0.1.169

- You can set up NVIDIA and Windows for 3D glasses and restore your previous settings at any time.
- Steri guides you through 3D setup and explains how to mark an issue while playing.
- The Manager detects existing 3D installations more reliably and fixes several issues when updating fixes.

## What changed in 0.1.168

- A problem retrying the catalogue connection in the tutorial has been fixed.
- The Manager checks the display and refresh rate again before applying the 3D output.
- Recovery after an interrupted installation has been improved. The Manager tells you when a review is needed.

## What changed in 0.1.167

- You can browse the 3D game catalogue offline.
- If a download is interrupted, you can retry it without closing the Manager.
- The tutorial keeps your saved 3D output if you cancel glasses synchronization.

## What changed in 0.1.166

- The tutorial guides you through setting up your glasses and playing your first game in 3D.
- You can save your preferred 3D output for compatible games.
- If a fix installation, update or removal is interrupted, the Manager tries to restore the previous state on startup.

## What changed in 0.1.165

- Scan your library without signing in. The 3D catalogue loads automatically.
- Improved glasses calibration and fixed 3D output selection in DirectX 11.
- You can uninstall 3D from each game’s details page.

## What changed in 0.1.164

- Steam games with guide-only fixes now appear as installed when the Manager finds them.
- Open the author’s instructions directly from your library.
- The Manager keeps more of your settings when you update a compatible fix.

## What changed in 0.1.163

- Link an unrecognized game to the catalogue and keep the link when you scan again.
- Sort **My games** and filter by genre.
- Ask **Steri (beta)** to help install a fix, choose a 3D output or set up your headset.

**Steri (beta)** is available to members on the **Beta tier and above**.

## What changed in 0.1.162

- Minor adjustments to game pages and DirectX 11 game detection.

## What changed in 0.1.155

- Scan a drive or folder from **Library**. The Manager now finds more games on Epic.
- Fixed duplicate entries and lost installation status after GEO-11 rescans, plus a setup issue with Samsung Bluetooth glasses.
- **The Witcher 3 DX12** · Free fix **0.1.17** adds support for the RTSS overlay, ReShade and RenoDX in 3D.

**StereoShutter 0.18.111.226** is available per game in **Components and updates**.

## What changed in 0.1.143

- The Manager finds more GOG installations of Guardians of the Galaxy and recognises more saved NVIDIA glasses profiles.
- Fixed three geo-11 download links and clarified which file to select for Trine Enchanted Edition.
- With compatible DirectX 12 fixes, the Manager warns you if the game stops sending frames at startup.

## What changed in 0.1.141

- You can now use the Manager in Simplified Chinese.
- Configure 3D shows the settings available for each game, with a short explanation under each one.
- In supported games, AutoDepth reduces how far nearby objects pop out of the screen. It is off by default and needs automatic convergence.
- The 3D guide lets you check for newly installed Steam games or add a game by choosing its .exe file.
- The Manager recognises the new versions of the 3D engine and StereoShutter. Updates keep the edition you use with your glasses.

### Also new since the previous GitHub release

- Explore **Discover 3D games** by genre. Hover over Steam artwork to see screenshots and available trailers.
- Return to your search and position in **My games**. The game page explains which 3D files need attention.
- Use **Remove from library** to reset a game's Manager entry without deleting the game or its saves.
- Guided troubleshooting includes more information about game detection and startup.

## What changed in 0.1.136

- Glasses now detects compatible three-monitor NVIDIA 3D Vision Surround setups.
- The Surround guide shows how to arrange your displays and select a compatible refresh rate.
- You can keep an existing Surround setup and see when LightBoost needs attention.
- The Manager recognizes the updated StereoShutter editions when configuring DLSS 5.
- StereoShutter restores monitor positions if they change when entering or leaving 3D Vision mode.

For the three-screen walkthrough, open **Glasses → NVIDIA 3D Vision Surround · LightBoost → Show setup steps** on a compatible setup. The online guide includes the controls for configuring a new group and the steps for keeping one that already works. [English guide](https://www.stereoshutter.com/guide/#surround) · [Guía en español](https://www.stereoshutter.com/es/guide/#surround)

## Previous release: 0.1.135

This update was distributed through the Manager's updater.

- Library search recognizes games in a “gog” folder at the root of another drive, including games with a separate launcher.
- When you download a fix, the Manager checks only that fix’s files.
- The Witcher 2: Enhanced Edition now offers its 3D fix on GOG and when you add `witcher2.exe` manually.
- In **Explore fixes**, open the **⋯** menu to download a ZIP for supported public fixes.

## Previous release: 0.1.134

- The tutorial guides you from choosing a game to selecting your screen or headset. The pictures help you identify your equipment, and you can go back without losing your game selection.
- If you use NVIDIA or Samsung glasses, the guide shows you which USB emitter or adapter to connect and when you need to synchronize your glasses.
- You can save the 3D output for one game or use it by default for compatible games. Each game keeps its custom output.
- In Glasses → System checks, you can see NVIDIA’s recommended settings separately from the hardware information Windows detects.

## Previous release: 0.1.130

- Fixed game launching from Ubisoft Connect, including Rayman Origins.
- Improved detection of Steam and Epic Games Store installations.

## Previous release: 0.1.126

- Fixed DX9 fix reinstallation for games including Alan Wake.
- Fixed a detection issue that could disable the Play button for a working DX9 fix in Resident Evil 6.
- Improved support log collection for DX9, geo-11 and DX12, including logs created manually.

## Previous release: 0.1.125

- Improve DX9 game detection and fix installation.
- Update StereoShutter independently while preserving game settings and output.
- Use one shared folder for the experimental DLSS 5 library.

## Previous release: 0.1.124

- Improve fix updates and recovery while preserving saved settings.
- Correct StereoShutter setup with protected Engine fixes.
- Update the bundled public StereoShutter runtime and improve cache handling.

## Previous release: 0.1.123

- Faster startup with your saved game library.
- More reliable account and fix catalogue updates.
- Clearer fix browsing, sorting and channel filters.
- More complete diagnostic ZIP reports.

## Previous release: 0.1.122

- Improved game recognition, cover images and duplicate handling.
- Improved compatible HelixMod imports and fix updates while keeping your settings.
- Easier account recovery after correcting the PC clock.
- More complete support reports.

## The Witcher 3: Wild Hunt — DirectX 12 fix 0.1.6

Improved diagnostic logging to help identify issues.

## Previous release: 0.1.121

- Import compatible fixes directly from ZIP, 7z and RAR archives.
- Improved game detection and missing cover artwork.
- More reliable fix updates while keeping your settings.
- Clearer connection diagnostics and support reports.

## Previous release: 0.1.120

- Fixed an installation error when adding StereoShutter to a game.
- Improved verification when installing compatible HelixMod fixes.

## Previous release: 0.1.119

- Hide games from your library, add search folders and browse the available fixes.
- Improved fix detection, downloads and preservation of your settings during updates.
- Fixed configuration saving when adding StereoShutter.
- Improved retrieval of missing Steam artwork.
- Guided troubleshooting: enable diagnostics, reproduce an issue and prepare a report to share by email, ZIP or Discord.

## Previous release: 0.1.116

- **Clearer game-fix release notes:** concise changes shown in the selected interface language,
  with seven translations instead of duplicated languages in one view.
- **Reviewed Witcher 3 instructions:** clean English and Spanish author guidance for the exact
  published The Witcher 3 DX12 fix 0.1.4.
- **More readable presentation:** improved layout for those notes and instructions,
  focusing on the player’s setup and the changes they need to know.

These are Manager display and documentation improvements. They do not change the game’s shaders,
Engine DLL or fix archive. Each game fix has its own version and release notes.

## Getting started

1. Extract the ZIP to a writable folder and keep its files together.
2. Run `StereoShutterManager.exe` and follow the setup guide. Choose the game, then the screen or headset you will use.
3. Read the game's instructions and install its compatible fix with the game closed. You can apply the chosen 3D output just to this game or make it the default for other compatible games.
4. For shutter glasses, connect the emitter or adapter shown in the guide. Keep the factory timing or a saved profile when the guide recognizes it. If synchronization is needed, follow the test and save the result before playing.

Components and game fixes download when requested. The application ZIP does not include games,
a collection of fixes or a universal Engine. Public fixes and general configuration do not require
sign-in; eligible early-access content uses the account system.

See [the project overview](README.md) and `docs/USER_GUIDE.md` inside the Manager ZIP.
The package also includes privacy information. The executable is unsigned; use the official release
and its published SHA-256 when checking the download.


