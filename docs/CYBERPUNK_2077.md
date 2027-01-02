# Cyberpunk 2077 2.51 · Free 3D for Steam and GOG

[Download StereoShutter Manager](https://github.com/murdavs/StereoShutter/releases/download/manager-v0.1.175/StereoShutterManager.zip) · [Español](CYBERPUNK_2077_ES.md)

**3D 1.0.3** · Install the free stable 3D fix in StereoShutter Manager 0.1.171 or later. You need your own copy of the game on Steam or GOG. No StereoShutter account is required.

**Native stereo 3D by CD PROJEKT RED**

**Adaptation and enhancements by murdavs · StereoShutter Team**

## What's new

- You can now move the weapon closer or farther away while aiming without changing its resting position.
- Your hands take up less of the screen when blocking with a katana or using iron sights.
- The weapon stands out more clearly from the dashboard. Hit indicators, scanner markers and vehicle reticles track the target’s depth more closely.
- There is less separation between the two images when you move up close to a character or grab someone from behind.

## Playing from the Manager

1. If you haven’t saved your settings yet, open Cyberpunk 2077 in 2D from your store. Apply your settings in the main menu and quit. You don’t need to start a new game. If you use Steam, keep it open.
2. With the game closed, select **Add 3D** or **Update 3D** on the game page. Under **Configure 3D**, choose your output. The default is **SBS** (side by side). For shutter glasses, select **StereoShutter**, your display and your glasses profile. Disable G-SYNC for that display and check the HDR setting if you use HDR.
3. At **100%**, each eye gets the resolution of your primary display. For better performance, try **75%** or **50%** when available. Choose your DLSS mode separately in the game.
4. Save and select **Launch game**. The Manager enables native 3D for the session and switches it off when you exit. If depth looks reversed, press **Ctrl + Alt + F9** once.

After changing Ray Tracing or Path Tracing, save your settings, quit the game and relaunch it from the Manager. The game selects reflection and shadow corrections at startup.

In Manager 0.1.171.1 you can save the brightness for your glasses even when HDR is off. Enable **Advanced options** to see the other picture settings.

If **Add 3D** recognises an installed fix, you can link it again without changing your game files. If it lists occupied paths, check which mod uses those files and back it up before disabling it.

To remove the fix, close the game and select **Uninstall 3D** on its page.

## Clear 3D images

Under **Settings → Graphics → Basic**, the Manager temporarily disables these five effects when available and restores your settings on exit. Check them again if you change your graphics preset while playing.

- **Depth of Field** and **Motion Blur** can blur objects as you look between near and distant points or turn the camera.
- **Vignette**, **Chromatic Aberration** and **Film Grain** can introduce dark edges, coloured fringes or different noise in each eye.

**Lens Flare** is optional. You can keep flares and halos around lights. Leave Dynamic Resolution Scaling off. If text looks doubled, enable the option that reduces interface post-processing under **Accessibility → Interface**.

## DLSS and Frame Generation

With the game closed, open **Configure 3D** in the Manager. You can turn Frame Generation off or choose **NVIDIA DLSS 2×** or **NVIDIA DLSS 3×** when available. This choice leaves upscaling unchanged.

If you prefer to set it in the game, launch in 2D and open **Settings → Graphics → Frame Generation**. Select **Off** or **NVIDIA DLSS**, apply your settings, quit and relaunch from the Manager. For DLSS Frame Generation, enable hardware-accelerated GPU scheduling (HAGS) in Windows and restart your PC if you change this setting.

AMD FSR Frame Generation is not supported in 3D yet. If AMD FSR Frame Generation is on, the Manager offers **Turn off and play** or, on a compatible NVIDIA GPU with HAGS active, **Use DLSS and play**. It saves your choice and starts the game in 3D without changing upscaling. **Cancel** leaves your settings unchanged.

- **Off** prioritises input response.
- **2×** adds one frame between real frames. Start here for shutter glasses at 60 cycles if you can sustain at least 30 rendered FPS.
- **3×** adds two frames between real frames. If the game offers Multi Frame Generation on your RTX 50 series GPU, select **fixed 3×**. At 90 cycles, aim for a steady 30 rendered FPS or more. Input response still depends on the underlying frame rate. If the motion feels uneven, reduce the graphics load or try 2×.
- **DLSS Balanced** is a good starting point. Try **Performance** if you need more FPS with Path Tracing, or **Quality** if you have headroom. Ray Tracing and Path Tracing do not require 3×. If objects leave trails when you turn, try disabling Ray Reconstruction.

The RTX 4090 supports 2× natively.

## Sights and optional apps

Adaptive aiming works automatically with supported optics. Aim at a nearby surface and then at a distant object. The central mark follows the target’s depth while the sight housing stays in place. If depth information is briefly unavailable, the mark holds its last setting. Some special optics retain their original behavior.

With shutter glasses, start RTSS before launching the game to see your graphs. If you use MSI Afterburner, select the readings you want to show in its Monitoring tab. Adjust the position, size and layout in RTSS. Direct SBS keeps the standard RTSS overlay.

ReShade and RenoDX are optional and installed separately. Local integration was tested with the 64-bit add-on build of ReShade 6.9.0. If another compatible loader already starts ReShade, avoid installing a second copy. The local integration looks for the supported build at **bin/x64/StereoShutterFX/ReShade64.dll**. Keep the DLLs installed by the Manager intact. If performance drops, compare the same scene with ReShade effects turned off.

## Three camera presets

In Manager 0.1.175, open **Configure 3D → Camera and HUD** and select a preset. Under aiming, **Convergence** moves the weapon closer or farther away while you aim. Each preset saves its own value.

With the game closed, edit the presets under **Camera and HUD**. In the game, hold **Ctrl + F2** to view your settings. Press **Xbox Guide** or **Ctrl + F7** to cycle through presets. If another app intercepts Guide, use the keyboard shortcut.

A fresh install comes with the **On foot** preset already tuned. Updates keep your saved settings.

1. **On foot** for exploring and aiming.
2. **Exterior** for third-person driving.
3. **Cabin** for reading the dashboard and looking out of the vehicle.

**Ctrl + Shift + F7** toggles automatic vehicle switching. Leaving the vehicle restores the preset you used on foot. To lock a preset, turn off automatic switching and select it manually.

## Adjust the active preset

Each preset saves your changes automatically. Automatic vehicle switching is shared across all three. Switching presets keeps your 3D output, DLSS and Frame Generation settings.

- **Scene** · Ctrl + F3 / F4 adjusts depth (25–600%). Ctrl + F5 / F6 adjusts convergence (25–750%). Ctrl + ← / → moves the scene farther away or closer (−150 to +150).
- **Weapon at rest** · Add Shift to those three shortcuts to adjust weapon depth (25–1200%), convergence (10–900%) or position (−124 to +150).
- **Depth while aiming** · Ctrl + ↓ / ↑ adjusts how much scene depth you keep (5–100%). Ctrl + Page Down / Page Up adjusts weapon depth (100–800%).
- **Weapon convergence while aiming** · **Ctrl + Delete** moves the weapon farther away and **Ctrl + Insert** brings it closer (−100 to +500 in steps of two). Zero is neutral. This also works when blocking with a katana if weapon depth while aiming is above 100%. The available range depends on the sight and is more limited inside a vehicle. If a high-powered scope shows **Locked**, your setting is saved but does not apply to that scope.
- **Dialogue and close-ups** · Ctrl + Shift + Page Down / Page Up adjusts the strength of the correction (0–100%). Zero turns it off.
- **Interface** · Ctrl + Shift + ↓ / ↑ moves the HUD farther away or closer (−100 to +150). Zero sets the base HUD at screen depth. Ctrl + Shift + H toggles adaptive HUD positioning, initially enabled.

## Report a problem with shutter glasses

With the game closed, open the game report in the Manager and select **Check next launch**. Start the game from the Manager. Press **Ctrl+Alt+F1** when you see flicker. Exit the game normally and leave the Manager open until StereoShutter closes. Choose **Show file** and review the local ZIP before sharing it directly with support. A **Previous ZIP (not attached)** belongs to an earlier session.
