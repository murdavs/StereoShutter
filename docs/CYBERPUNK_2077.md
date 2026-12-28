# Cyberpunk 2077 2.51 · Free 3D for Steam and GOG

[Download StereoShutter Manager](https://github.com/murdavs/StereoShutter/releases/download/manager-v0.1.170/StereoShutterManager.zip) · [Español](CYBERPUNK_2077_ES.md)

**3D 1.0.0** · Install the free 3D fix in StereoShutter Manager. You need your own copy of the game on Steam or GOG.

**Native stereo 3D by CD PROJEKT RED**

**Adaptation and enhancements by murdavs · StereoShutter Team**

## What's new

- The 3D fix is now free for the Steam and GOG editions of Cyberpunk 2077. No StereoShutter account is required.
- Depth changes more smoothly during reloads, close combat and conversations.
- With DLSS Frame Generation 2× or 3× and a 10-bit image, the hit marker and vehicle targeting brackets better match the distance to the target.
- Stereo resumes more smoothly when you leave a menu with DLSS Frame Generation 2× or 3×.

## Playing from the Manager

1. You need a copy of the game and an up-to-date StereoShutter Manager. If this is your first time, open Cyberpunk in 2D, apply your settings in the main menu and quit. Keep Steam open if you use it.
2. With the game closed, select **Add 3D** or **Update 3D** on the game page. Under **Configure 3D**, choose your output. The default is **SBS** (side by side). For shutter glasses, select **StereoShutter**, your display and your glasses profile. Disable G-SYNC for that display and check the HDR setting if you use HDR.
3. At **100%**, each eye gets the resolution of your primary display. For better performance, try **75%** or **50%** when available. Choose your DLSS mode separately in the game.
4. Save and select **Launch game**. The Manager enables native 3D for the session. Keep it enabled. If depth looks reversed, press **Ctrl + Alt + F9** once.

To remove the fix, close the game and select **Uninstall 3D** on its page.

## Clear 3D images

Under **Settings → Graphics → Basic**, the Manager temporarily disables these five effects when available and restores your settings on exit. Check them again if you change your graphics preset while playing.

- **Depth of Field** and **Motion Blur** can blur objects as you look between near and distant points or turn the camera.
- **Vignette**, **Chromatic Aberration** and **Film Grain** can introduce dark edges, coloured fringes or different noise in each eye.

**Lens Flare** is optional. You can keep flares and halos around lights. Leave Dynamic Resolution Scaling off. If text looks doubled, enable the option that reduces interface post-processing under **Accessibility → Interface**.

## DLSS and Frame Generation

If AMD FSR Frame Generation is on, the Manager offers **Turn off and play** or, on a compatible NVIDIA GPU with HAGS active, **Use DLSS and play**. It saves your choice and starts the game in 3D without changing upscaling. **Cancel** leaves your settings unchanged.

Under **Settings → Graphics → Frame Generation**, select **Off** or **NVIDIA DLSS**. Apply changes, quit and relaunch from the Manager. AMD FSR Frame Generation is not supported in 3D yet. You can keep your upscaling method. For DLSS Frame Generation, enable hardware-accelerated GPU scheduling (HAGS) in Windows and restart your PC if you change this setting.

- **Off** prioritises input response.
- **2×** adds one frame between real frames. Start here for shutter glasses at 60 cycles if you can sustain at least 30 rendered FPS.
- **3×** adds two frames between real frames. If the game offers Multi Frame Generation on your RTX 50 series GPU, select **fixed 3×**. At 90 cycles, aim for a steady 30 rendered FPS or more. Input response still depends on the underlying frame rate. If the motion feels uneven, reduce the graphics load or try 2×.
- **DLSS Balanced** is a good starting point. Try **Performance** if you need more FPS with Path Tracing, or **Quality** if you have headroom. Ray Tracing and Path Tracing do not require 3×. If objects leave trails when you turn, try disabling Ray Reconstruction.

The RTX 4090 supports 2× natively.

## Three camera presets

With the game closed, edit the presets under **Camera and HUD**. In the game, hold **Ctrl + F2** to view your settings. Press **Xbox Guide** or **Ctrl + F7** to cycle through presets. If another app intercepts Guide, use the keyboard shortcut.

Each pair of percentages gives **depth and convergence**, in that order. These are starting values relative to each camera. Updates preserve your saved presets.

1. **On foot** for exploring and aiming. Scene 334% and 29%. Weapon 800% and 600%.
2. **Exterior** for third-person driving. Scene 400% and 150%. Weapon 600% and 450%.
3. **Cabin** for reading the dashboard and looking out of the vehicle. Scene 55% and 500%. Weapon 400% and 300%.

**Ctrl + Shift + F7** toggles automatic vehicle switching. Leaving the vehicle restores the preset you used on foot. To lock a preset, turn off automatic switching and select it manually.

## Adjust the active preset

Each preset saves your changes automatically. Automatic vehicle switching is shared across all three. Switching presets keeps your 3D output, DLSS and Frame Generation settings.

- **Scene** · Ctrl + F3 / F4 adjusts depth. Ctrl + F5 / F6 adjusts convergence. Ctrl + ← / → moves the scene farther away or closer.
- **Weapon** · Add Shift to those three shortcuts to adjust the weapon separately.
- **Aiming** · Ctrl + ↓ / ↑ adjusts the amount of scene depth retained while aiming (initially 70%). Ctrl + Page Down / Page Up adjusts weapon depth while aiming (initially 400%).
- **Dialogue** · Ctrl + Shift + Page Down / Page Up adjusts close-up correction. It starts at 100%. Zero turns it off.
- **Interface** · Ctrl + Shift + ↓ / ↑ moves the HUD farther away or closer. It starts at +60. Zero sets the base HUD at screen depth. Ctrl + Shift + H toggles adaptive HUD positioning, initially enabled.
