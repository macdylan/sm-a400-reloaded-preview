# Install and rollback guide

> For **Snapmaker Artisan (A400)** · preview **v4.0.0-preview.1** (2026-12-12)
>
> Back to the [project page](README.md)

## Before you start

- **Artisan (A400) only** — do not flash any other Snapmaker model.
- This package **replaces both the screen-side and controller firmware**; the two sides
  take effect together.
- Prepare a USB drive formatted as **FAT32**, large enough to hold the update file.
- Make sure the machine has a stable power supply. During the update, **do not power off,
  do not unplug the drive, and do not shut the machine down**.
- Note down your current firmware version (**Settings → About**) in case you need to compare
  later.
- Back up any important print files and personal settings from the screen first.

## Install steps

1. **Download the package** from
   [Releases](https://github.com/macdylan/sm-a400-reloaded-preview/releases): `update.bin`.
2. **Copy it to the drive**: place it in the root of the USB drive. Don't rename it and
   don't unzip anything.
3. **Plug the drive in**: use the USB port on the screen side.
4. **Start the update**: go to **Settings → Firmware Update → Select update file**, choose
   `update.bin`, and confirm.
5. **Wait for it to finish**: the update usually takes several minutes. **The progress bar
   may sit still for a while — that is normal.** Wait patiently and don't touch the machine
   mid-update. If it stays stuck for more than 15 minutes, you can reboot and try again.
6. **It restarts on its own**: when the update completes, the machine reboots by itself.
7. **Confirm the version**: after the reboot, go to **Settings → About**. Seeing
   v4.0.0-preview.1 means the update succeeded.

## If something goes wrong during the update

| Symptom | What to do |
|---|---|
| Progress bar stuck for a long time | This is normal — keep waiting, and do not unplug the drive or power off. If it stays stuck for more than 15 minutes, reboot and try again. |
| Update reported as failed | Reboot and run the update once more; if it still fails, download the package again and make sure the file is intact. |
| Black screen, machine won't boot | Don't keep power-cycling it. Flash the official firmware package from a USB drive (next section), or contact Snapmaker support. |

## Rolling back to official firmware

1. Download the official Artisan firmware package from
   [support.snapmaker.com](https://support.snapmaker.com).
2. Copy it to the root of the USB drive.
3. Flash it the same way (**Settings → Firmware Update → Select update file**).
4. The official package **also rolls back the controller firmware**, returning the machine
   to the factory state.

> Rolling back overwrites both the screen side and the controller. Back up the files and
> settings on the screen beforehand.

## FAQ

**The interface language is wrong after updating?**
The interface follows the system language, and you can change it in Settings. This release
supports 简体中文, English, and Deutsch.

**Do I need to recalibrate after updating?**
We recommend one full calibration pass (especially bed leveling and Z-offset) and confirming
accuracy before starting a real job.

**Can I update only the screen and leave the controller alone?**
This preview is a single full-machine package; both sides are updated together and can't be
selected separately.

**Can I still go back to the official firmware afterwards?**
Yes, at any time — flash the official package the same way. It requires a USB drive, and the
controller is rolled back too.

## Risk notice

Flashing non-official firmware **may void your warranty** and carries a risk of damaging the
machine if something goes wrong. Please read the [disclaimer](README.md#disclaimer) in full
before proceeding. You flash it entirely at your own risk.
