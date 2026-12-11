# Snapmaker Artisan Reloaded (Preview)

**A community-driven, reloaded firmware for the Snapmaker Artisan** — not just the
touchscreen app, but the whole machine firmware stack: a rebuilt touchscreen interface
plus a corrected main-controller firmware, covering 3D printing / laser engraving / CNC
machining, running on the Artisan's built-in 7-inch touchscreen.

[简体中文 »](README.zh-CN.md)

> **First preview release v4.0.0-preview.1 · 2026-12-12**
> [Download firmware](https://github.com/macdylan/sm-a400-reloaded-preview/releases) ·
> [Install & roll back](INSTALL.md) · [Report an issue](#feedback)

| Item | Details |
|---|---|
| Current version | v4.0.0-preview.1 (preview) |
| Release date | 2026-12-12 |
| Supported machine | Artisan (A400); other Snapmaker models are not supported |
| UI languages | 简体中文 / English / Deutsch |
| License | [CC BY-NC-SA 4.0](LICENSE) (non-commercial) |
| Full source code | Planned for release before 2027-01-31 |

## Contents

- [What is this?](#what-is-this)
- [What's new in this release](#whats-new-in-this-release)
- [What's in the preview](#whats-in-the-preview)
- [Installing and rolling back](#installing-and-rolling-back)
- [First FDM print](#first-fdm-print)
- [Known issues](#known-issues)
- [Project status](#project-status)
- [Feedback](#feedback)
- [Support this project](#support-this-project)
- [License](#license)
- [Disclaimer](#disclaimer)

## What is this?

Two cooperating firmware layers live inside the Artisan: the **touchscreen interface**,
and the **Marlin-based main controller firmware** on the motion board. Snapmaker has
published the sources of both layers. This project rebuilds the pair from the ground up:
on the screen side, the code serves only the Artisan, the interface has been redesigned
end to end, and every command sent to the machine has been audited one by one; on the
controller side, upstream fixes are backported, the communication parser is hardened, and
motion-safety issues are repaired. Wherever a defect lives, it gets fixed in that layer —
never papered over in the UI.

The result flashes as a standard firmware update package built to the same specification
as the factory original — **no hardware modifications required**.

### YouTube:

<p>
  <a href="https://www.youtube.com/watch?v=08Wyo__La5Q">
    <img src="https://img.youtube.com/vi/08Wyo__La5Q/maxresdefault.jpg" alt="Snapmaker Artisan Reloaded (Preview) — intro video" width="800">
  </a>
</p>

## What's new in this release

### A refreshed interface

- Home, Files, Settings, and Control have all been rebuilt, with common actions reachable
  in two taps or fewer.
- Four built-in themes — Standard, Light, Lavender, and Bamboo — to suit different lighting
  conditions.
- Changing modules or hotends is now a guided, step-by-step flow with fewer steps and
  clearer instructions.
- Files are labeled by toolhead (3D printing / laser / CNC), and files that can't be used
  are blocked before you start.
- Supports 简体中文, English, and Deutsch.

### Safer operation

- The machine won't move until it has been homed; every entry point walks you through
  homing first.
- Laser authorization uses a USB drive as a key instead of typing verification codes over
  and over — pull the key and the laser cannot fire.
- When a job stops or completes, the hotend, bed, laser, and spindle are shut off
  automatically.
- If the machine is busy or the connection is down, a remote print request is refused
  outright, with the reason given.

### Calibration that's more accurate and less tedious

- New vibration-compensation wizard: print a test tower, pick the value from the scale, and
  the setting is re-verified automatically before printing starts.
- New K-factor test tower and material library with presets for common materials, so a
  filament change no longer means digging through the manual.
- Z-offset calibration has been rebuilt, with a preparation step and backlash prompts for
  better calibration accuracy.
- Bed center height is re-checked automatically before printing starts, for a more reliable
  first layer.
- A bed mesh heatmap shows the height across the whole bed at a glance, with outliers
  marked directly.
- Bed leveling now includes preheating and soak time, avoiding errors from hot/cold
  differences at the edges.
- Tool touch-off and edge-finding flows have been rebuilt, confirming the active coordinate
  system before the origin is written.

### More responsive manual control

- Rapid tapping and press-and-hold moves no longer stutter, and motion stops the moment you
  release.
- XY, Z, and the rotary axis each have their own panel, and you can also enter a value to
  move directly.
- The homing page shows live machine and work coordinates, with each axis's motion status
  visible at a glance.
- Bluetooth gamepads are supported, with customizable button mapping and a handwheel-like
  feel.

### Printing and files

- Large file uploads are more reliable, and progress and time remaining follow the
  machine's actual progress.
- Resume-after-power-loss is more reliable, restoring from the break point on restart.
- Multi-plate 3MF files are supported and can be printed plate by plate.
- Files from Luban, OrcaSlicer, and LightBurn are recognized.
- Reprinting the same file skips the second confirmation; a sample model is built in, so
  the machine is ready to try out of the box.
- Long prints no longer stop or lose state for no apparent reason.

### Remote control and notifications

- The screen itself is a print server: open it in a browser to view and control the
  machine, discovered automatically on your local network.
- Compatible with the Moonraker and OctoPrint protocols, so existing ecosystem tools can
  connect directly.
- Integrated with Snapmaker Orca — send a sliced job straight to the machine.
- Events such as filament runout, completion, and faults can be pushed to your phone
  (Bark / custom Webhook).

### Game center

- Four built-in mini-games — Snake, 2048, Blocks, and Stellar Exodus — to pass the time
  while a print runs.
- Games run independently, so a crash can't affect the print in progress.

### Faster and more stable

- Faster startup and smoother page transitions.
- The link between screen and controller is more stable, and data readouts update more
  smoothly.

### Main controller firmware

- Backports fixes that upstream Marlin has already landed, bringing behavior closer to
  mainline.
- Hardens the communication parser, so malformed data can no longer wedge the board.
- Fixes and adds probing commands to improve machine motion safety.
- Status reports no longer block each other when several tasks run concurrently.

## What's in the preview

| Content | Details |
|---|---|
| Package | A single `.bin` that replaces both the screen-side and controller firmware |
| Screen side | The new interface, supporting dual extruder / 10W laser / 2W infrared laser / CNC toolheads |
| Controller side | A corrected Marlin-based build with upstream backports and motion-safety fixes |
| Installation | Standard USB-drive update flow, no disassembly required |
| Rollback | Reflash the official firmware package the same way |

> Snapmaker 2.0 series toolheads (single extruder, 1.6W laser, etc.) are not supported.

## Installing and rolling back

1. Download `update.bin` and copy it to the root of a USB drive (FAT32).
2. Plug the drive into the USB port on the screen side.
3. Go to **Settings → Firmware Update → Select update file**, choose `update.bin`, and
   confirm.
4. Wait for the update to finish; do not power off or unplug the drive during the process.
5. After the update, we recommend a **factory reset** to clear leftover settings that could
   cause odd behavior.

To return to the official firmware, download the official package from Snapmaker and flash
it the same way; the controller firmware is rolled back along with it. For full steps,
failure handling, and caveats, see **[Install and rollback](INSTALL.md)**.

## First FDM print

Before your first FDM print, do two things:

1. **On-screen calibration**: Home → Calibration center, run **Z Offset Calibration** first,
   then **Bed Leveling**. The print start reuses the probe reference and the bed mesh; without
   these two, nozzle cleaning and Z probing are refused by the firmware.
2. **Slicer setup**: follow the [OrcaSlicer setup guide](ORCA.md) to paste the start / end /
   tool-change blocks by hand. Once the related Snapmaker Orca / OrcaSlicer features are merged
   and released, the preset will include them and no manual setup will be needed.

Both are one-time jobs. Every print afterwards cleans the nozzle, probes Z, and purges
automatically, with stage cards shown on screen.

## Known issues

- This is the first preview, and a few calibration flows are still being verified — please
  report any deviation you run into.
- The laser feature needs a USB drive as an authorization key.
- Bluetooth gamepads are supported primarily as Switch Pro and Xbox controllers; other
  models may not map every button.
- Compatibility with third-party remote printing tools is still being improved.
- Rolling back requires a USB drive, and also rolls back the controller firmware.

## Project status

Updated: **2026-12-12**

| Milestone | Status |
|---|---|
| Interface rebuild: Home / Files / Settings / Control | ✅ 2026-10 |
| Calibration center and accuracy improvements | ✅ 2026-11 |
| Print stability and resume-after-power-loss | ✅ 2026-11 |
| Remote printing and notifications | ✅ 2026-12 |
| Game center | ✅ 2026-11 |
| Main controller firmware update | ✅ 2026-12 |
| **First preview (full-machine update package)** | ✅ **2026-12-12** |
| Install and rollback guide | ✅ Ships with the preview |
| **Full source code release** | 📅 Before 2027-01-31 |

## Feedback

Report issues on [Issues](https://github.com/macdylan/sm-a400-reloaded-preview/issues),
and please include:

- Machine and toolhead (e.g. dual extruder 0.4 / 10W laser)
- Steps to reproduce, and what the screen actually showed
- System logs: **Settings → About → Export system logs**, optionally to a USB drive

You can also leave comments under the [YouTube video](https://www.youtube.com/watch?v=08Wyo__La5Q).
If this project helps you, a Star helps others find it.

## Support this project

If this project helps you, consider supporting it — all donations go into a development
fund for this project and are distributed to its contributors —
[ko-fi.com/macdylan](https://ko-fi.com/macdylan)

## License

This project is licensed under the **Creative Commons Attribution-NonCommercial-ShareAlike
4.0 International license ([CC BY-NC-SA 4.0](LICENSE))**: free to use, modify and share
for **any non-commercial purpose** (personal use, study, community development, etc.),
provided you give attribution and share derivatives under the same license. **Any
commercial use requires the author's prior written permission** — including selling the
firmware, selling devices pre-flashed with it, or any other paid distribution.

## Disclaimer

This is an **unofficial community project**, not affiliated with, endorsed by, or supported
by Snapmaker. "Snapmaker" and "Artisan" are trademarks of Snapmaker Inc., used here only to
describe compatibility. The project is built on the screen-app and controller-firmware
sources publicly published by Snapmaker; all modifications made here will be fully
published with the source release.

**This is a preview release — expect bugs.** Using this firmware may void your warranty.
The firmware is provided "as is", and the author accepts **no liability whatsoever for any
damage** arising from its use — including but not limited to device damage, property damage,
or personal injury. You flash it entirely at your own risk.
