# What's new in StereoShutter

## Manager 0.1.175

- With NVIDIA 3D Vision, we improved how LightBoost turns on and off and fixed the eye order in Cyberpunk 2077.
- We fixed access to NVIDIA glasses calibration on compatible TVs and clarified USB emitter messages.
- We improved Cyberpunk 2077 diagnostic reports for all glasses. StereoShutter now checks GPU usage by other apps only at startup.

## Manager 0.1.174

- We improved LightBoost brightness during play and how the monitor settings are restored when you exit.
- We fixed display detection and saving in Glasses and added a warning when G-SYNC interferes with 3D Vision.
- We reduced the Manager’s GPU usage when starting Cyberpunk 2077 and prevented warnings about brief usage spikes.

## Manager 0.1.173

- We fixed LightBoost activation in Cyberpunk 2077 and added alerts for 3D Vision monitors.
- We improved Samsung glasses synchronization and fixed refresh rate selection on OLED displays.
- You can now include a reply email address when submitting a diagnostic report.

## Manager 0.1.172

- You can now choose any patch version available to you in the catalogue, including an earlier one.
- We improved Samsung 3D output, weapon settings and screen resolution restoration after exiting Cyberpunk 2077.
- We fixed errors when updating and recovering 3D patch installations.

## Manager 0.1.171.1

- Updated the HDR options for Cyberpunk 2077.
- The Manager preserves manual changes to engine.ini and warns you if the 3D output or resolution changes while you edit these settings.
- Fixed an issue that prevented Manager settings from being saved after closing Cyberpunk 2077.

## Manager 0.1.171

- In Cyberpunk 2077, we improved Samsung Odyssey 3D compatibility and added Frame Generation settings, plus picture and HDR brightness controls for 3D glasses.
- When you play with NVIDIA glasses, the Manager detects if stereoscopic 3D is enabled in the driver and offers to turn it off to avoid conflicts.

## Manager 0.1.170

- You can now play Cyberpunk 2077 in 3D for free without an account. You can choose the resolution per eye and adjust frame generation in the Manager.

## Manager 0.1.169.2

- Fixed issues installing 3D in Cyberpunk 2077 and starting some DirectX 11 games.

## Manager 0.1.169.1

- Accessibility improvements and minor fixes.

## Manager 0.1.169

- You can set up NVIDIA and Windows for 3D glasses and restore your previous settings at any time.
- Steri guides you through 3D setup and explains how to mark an issue while playing.
- The Manager detects existing 3D installations more reliably and fixes several issues when updating fixes.

## Manager 0.1.168

- A problem retrying the catalogue connection in the tutorial has been fixed.
- The Manager checks the display and refresh rate again before applying the 3D output.
- Recovery after an interrupted installation has been improved. The Manager tells you when a review is needed.

## Manager 0.1.167

- You can browse the 3D game catalogue offline.
- If a download is interrupted, you can retry it without closing the Manager.
- The tutorial keeps your saved 3D output if you cancel glasses synchronization.

## Manager 0.1.166

- The tutorial guides you through setting up your glasses and playing your first game in 3D.
- You can save your preferred 3D output for compatible games.
- If a fix installation, update or removal is interrupted, the Manager tries to restore the previous state on startup.

## Photos 1.0.4

To hide the file name and photo details when browsing, turn off **Screen → Show photo info**. Press **I** to see them on demand.

## Manager 0.1.165

- Scan your library without signing in. The 3D catalogue loads automatically.
- Improved glasses calibration and fixed 3D output selection in DirectX 11.
- You can uninstall 3D from each game’s details page.

## Manager 0.1.164

The Manager now detects installed Steam games even when only a guide is available. You can open the author’s instructions directly from your library.

## Manager 0.1.163

- Link an unrecognized game to the catalogue and keep the link when you scan again.
- Sort **My games** and filter by genre.
- Ask **Steri (beta)** to help install a fix, choose a 3D output or set up your headset.

**Steri (beta)** is available to members on the **Beta tier and above**.

## Manager 0.1.162 and Standalone Public 0.18.111.228

**Manager** · Minor adjustments to game pages and DirectX 11 game detection. **Steri (beta)** is available to members on the **Beta tier and above**.

**Standalone Public 0.18.111.228** includes the updated StereoShutter and Feedback tools for games, Player and Photos. With shutter glasses, the new default timing helps keep 60 or 90 stereo pairs per second when a frame arrives late, reducing drops to 30 or 45.

## Manager 0.1.155

- Scan a drive or folder from **Library**. The Manager now finds more games on Epic.
- Fixed duplicate entries and lost installation status after GEO-11 rescans, plus a setup issue with Samsung Bluetooth glasses.
- **The Witcher 3 DX12** · Free fix **0.1.17** adds support for the RTSS overlay, ReShade and RenoDX in 3D.

**StereoShutter 0.18.111.226** is available per game in **Components and updates**.

## Manager 0.1.143

The Manager is better at finding games and recognising saved NVIDIA glasses profiles. Compatible DirectX 12 fixes can also flag a frozen image at startup.

## Manager 0.1.141 and Standalone Public 0.18.111.222

**New in the Manager** · Find newly installed Steam games from the 3D setup guide. You can also add a game by selecting its executable. **Configure 3D** explains the settings available for each game, including optional AutoDepth on supported titles. The interface now includes Simplified Chinese.

In compatible games running at 60 stereo pairs per second, StereoShutter can pick up a late pair within the same cycle. This gives both eyes a chance to see the new frame without waiting another full cycle.

- **The Witcher 3: Wild Hunt (DirectX 12)** is available free in the Manager. Version **0.1.16** adds optional AutoDepth for close-ups.
- **Marvel’s Guardians of the Galaxy (DirectX 12)** is available in the Manager for **Beta members and above**. [Watch in HSBS](https://youtu.be/o5SOav5gt_o) · [Watch in red/cyan anaglyph](https://youtu.be/JpB91iLjDSk) · 4K at 60 FPS.

[Manager release notes](MANAGER_RELEASE_NOTES.md) · [Standalone release notes](RELEASE_NOTES.md)

## Manager 0.1.136 and Standalone 0.18.111.221

- **Three-screen NVIDIA 3D Vision Surround.** Open **Glasses** to check a compatible three-monitor setup. The guide shows how to order the displays and choose a refresh rate they share. If all three already work in 3D, you can start playing with your existing setup. [Surround guide](https://www.stereoshutter.com/guide/#surround)
- **Monitor positions.** When entering or leaving 3D Vision mode causes Windows to rearrange the desktop, StereoShutter restores the saved positions once it recognizes the same displays.
- **DLSS 5.** The Manager recognizes the updated StereoShutter editions when configuring this experimental member feature.
- **Standalone tools.** The Public download includes the presenter for games, Player 1.0.4, Photos 1.0.3 and the tools to prepare LightBoost or undo a previous preparation. [Standalone notes](RELEASE_NOTES.md)

The [Manager release notes](MANAGER_RELEASE_NOTES.md) also cover the guided display setup, improved GOG detection and manual ZIP downloads introduced in earlier updates. [Full changelog](CHANGELOG.md)

## Earlier highlights since StereoShutter 0.18.83

## 🕶️ StereoShutter 0.18.111.209

- **Works with HAGS** (hardware-accelerated GPU scheduling), the Windows setting that frame generation needs.
- **Steadier glasses:** after a hitch of the PC, a short flat moment instead of a picture in the wrong eye.
- **Less GPU presentation work in the image–image–black mode**, with the same picture on screen. This reduces StereoShutter’s output work, not the game’s rendering cost by a factor of three.
- **Bright-area limit for OLED monitors with HDR**, against the flicker of large bright areas such as sky, sand or snow (Ctrl+Alt+End).
- **3D photos of your games** with Ctrl+Alt+P: side-by-side, HDR and anaglyph.
- **32-bit DirectX 11 games**, and more refresh rates (300 Hz and 371–555 Hz, not yet tried on such monitors).

## 📺 Samsung 3D TV glasses (experimental)

- **Samsung SSG-5100GB glasses over Bluetooth** with a TP-Link UB500 USB adapter on an OLED monitor at 240 or 360 Hz: no NVIDIA emitter needed. 60 stereo pairs a second; support is still being refined.
- **One general glasses profile** for every game, in StereoShutter Engine fixes and in geo-11 games. NVIDIA 3D Vision glasses work as before.

## 🧩 StereoShutter Manager 0.1.116

[Download Manager](https://github.com/murdavs/StereoShutter/releases/latest/download/StereoShutterManager.zip), the recommended free application for getting started. It is supplied in its own ZIP alongside standalone StereoShutter.

- **One program for everything:** it finds your installed games and installs, updates and removes their 3D fixes, with backups to go back.
- **HelixMod (geo-11) fixes and StereoShutter Engine fixes** in one library, with each author's instructions and credits.
- **Glasses, 3D output and game settings** set up from the same place. Free fixes need no account or sign-in; Ko-fi members get early access.

**New in 0.1.116:** concise fix release notes in the interface language, seven translations, reviewed English/Spanish Witcher 3 instructions and clearer layout without duplicated languages. [Manager notes](MANAGER_RELEASE_NOTES.md).

## 🎮 StereoShutter Engine: DirectX 12 in geometric 3D

Engine game fixes are separate releases, not part of this StereoShutter ZIP. Availability is announced with each fix.

- **Each eye is rendered from its own camera**, not converted from a depth map.
- **Ray tracing, DLSS Super Resolution and DLSS Frame Generation in both eyes.**
- **Outputs:** 3D Vision glasses (and Samsung ones, experimental) through StereoShutter, native Leia SR, side-by-side and top-bottom (half or full), anaglyph, interlaced, checkerboard and Katanga.

## 🐺 Games

- **The Witcher 3 (DirectX 12)** is the first Engine title. Work on its separate fix includes steadier automatic convergence in conversations, name labels at the depth of their characters (on horseback too), and terrain and hair corrections. Its version and download are announced separately.
- **Marvel's Guardians of the Galaxy** is next, and **Star Wars Outlaws** is in development.

Copyright (C) 2026 murdavs. NVIDIA, 3D Vision, DLSS and the names of the games and other products are trademarks of their owners; StereoShutter is not made, supported or endorsed by them.
