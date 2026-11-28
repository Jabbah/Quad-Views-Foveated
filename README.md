# Foveated Rendering via Quad Views

In layperson's terms:

This software lets you use Eye-Tracked Foveated Rendering (sometimes referred to as Dynamic Foveated Rendering) with your Pimax Crystal, Meta Quest Pro, and other headsets supporting eye tracking via OpenXR in games using the [quad views rendering](https://github.com/mbucchia/Quad-Views-Foveated/wiki/What-is-Quad-Views-rendering%3F) technique like Digital Combat Simulation (DCS) and Pavlov VR.

In technical terms:

This software enables OpenXR apps developed with [`XR_VARJO_quad_views`](https://registry.khronos.org/OpenXR/specs/1.0/html/xrspec.html#XR_VARJO_quad_views) and optionally [`XR_VARJO_foveated_rendering`](https://registry.khronos.org/OpenXR/specs/1.0/html/xrspec.html#XR_VARJO_foveated_rendering) to be used on platforms that do not typically support those extensions. It composes each quad view projection layer into a stereo projection layer, and uses the eye tracking support on the device to make the inner projection views follow the eye gaze.

DISCLAIMER: This software is distributed as-is, without any warranties or conditions of any kind. Use at your own risks.

## About this fork

The original project by Matthieu Bucchianeri is no longer maintained. This fork is maintained by [Jabbah](https://github.com/Jabbah). Please report issues on [this fork's issue tracker](https://github.com/Jabbah/Quad-Views-Foveated/issues).

Changes in this fork:

### Version 1.2.0

- **Direct3D 12 support.** Previously the layer only supported Direct3D 11 and turned itself off for Direct3D 12 games, so those games never offered quad views. It now supports Direct3D 12 apps (for example Assetto Corsa EVO) through D3D11On12 interop. The log shows `Using D3D12 via D3D11On12 interop` when this path is active. Direct3D 11 apps work as before (tested with DCS World).
- **Focus-area outline (debug).** New `debug_focus_border` setting that draws a green outline around the high-resolution focus area, so you can check its size and position in the headset. The value is the line thickness in pixels; `0` (the default) turns it off. For example, in `%LocalAppData%\Quad-Views-Foveated\settings.cfg`:

  ```
  debug_focus_border=4
  ```

  This is useful together with these existing settings for fixed foveated rendering (when no eye tracker is available):
  - `horizontal_fixed_section` and `vertical_fixed_section` set the size of the focus area.
  - `horizontal_fixed_offset` is applied in opposite directions for each eye, so it works as a convergence adjustment. Negative values move both areas towards the nose.
  - `vertical_fixed_offset` moves both areas up or down.

  Settings are read when the game starts, so restart the game after changing them.

Releases for this fork are on the [Releases page](https://github.com/Jabbah/Quad-Views-Foveated/releases). The [original wiki](https://github.com/mbucchia/Quad-Views-Foveated/wiki) still applies for everything else.

# Details and instructions on the [the wiki](https://github.com/mbucchia/Quad-Views-Foveated/wiki)!

## Setup

Download the latest version from the [Releases page](https://github.com/Jabbah/Quad-Views-Foveated/releases). Find the installer program under **Assets**, file `Quad-Views-Foveated-<version>.msi`.

More information on the [the wiki](https://github.com/mbucchia/Quad-Views-Foveated/wiki)!

For troubleshooting, the log file can be found at `%LocalAppData%\Quad-Views-Foveated\Quad-Views-Foveated.log`.

## Donate

Donations are welcome and totally optional. Please use [my GitHub sponsorship page](https://github.com/sponsors/mbucchia) to make one-time or recurring donations!

Thank you!

## Special thanks

Thanks to my beta testers for helping throughout development and release (in alphabetical order):

- BARRACUDAS
- edmuss
- MastahFR
- mfrisby
- Omniwhatever
- xMcCARYx
