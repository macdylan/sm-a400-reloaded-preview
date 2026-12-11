# OrcaSlicer setup and first-time FDM printing

> For preview **v4.0.0-preview.1** · Back to the [project page](README.md) ·
> Installation and rollback: [install guide](INSTALL.md)

Before printing FDM on this machine, two things must come first: **Z-offset calibration and bed
leveling on the screen**, and **replacing the default start / end / tool-change G-code in the
slicer**. The first determines whether the probe reference and bed mesh are valid; the second
determines whether every print start automatically cleans the nozzle, probes Z, and purges.
Both are one-time jobs — after that, every print is handled automatically.

> **Manual setup is required for this release.** These three G-code blocks will be built into
> the machine preset once the related Snapmaker Orca / OrcaSlicer features are merged and
> released, and manual pasting will no longer be needed. Until then, follow this guide.

## Contents

- [Step 1: On-screen calibration (required, order matters)](#step-1-on-screen-calibration-required-order-matters)
- [Step 2: Manual OrcaSlicer setup](#step-2-manual-orcaslicer-setup)
- [The three G-code blocks](#the-three-g-code-blocks)
- [What the screen shows when a print starts](#what-the-screen-shows-when-a-print-starts)
- [FAQ](#faq)

## Step 1: On-screen calibration (required, order matters)

| Order | What | Where | Why it's required |
|---|---|---|---|
| 1 | Z Offset Calibration | Home → Calibration center → Z Offset Calibration | Sets the probe (sensor travel) reference; if it's off, the mesh probing and the first-layer height will be wrong |
| 2 | Bed Leveling | Calibration center → Bed Leveling | The start G-code relies on the bed mesh; with an invalid mesh, nozzle cleaning and Z probing are refused by the firmware |

Notes:

- Bed leveling includes preheating and soak time. It's best to let the flow finish; if you're
  confident, you can also stop the soak and go straight to auto leveling.
- After changing the hotend or nozzle, or re-installing the printhead, redo Z Offset Calibration.
  It takes about 12–15 minutes, and it's worth it for perfect prints.
- Start your first FDM print only after both are done.

## Step 2: Manual OrcaSlicer setup

The following is the **manual setup flow for this release**. Once the machine preset ships these
blocks, this section can be skipped.

We recommend **Snapmaker Orca**, which bundles the Artisan profile and the placeholders required.
Upstream OrcaSlicer lacks the tool-change positioning placeholders, so the lift and positioning
in the tool-change block are skipped.

1. Open Snapmaker Orca → Add printer → choose **Snapmaker Artisan**.
2. Go to **Printer Settings → Machine G-code**.
3. Paste the three blocks below into the matching fields:
   - **Start G-code**
   - **End G-code**
   - **Filament change / Tool change G-code**
4. You **must** set `standby_temperature_delta = -60` (under filament settings). It sets the idle
   temperature of the old nozzle during a tool change; slicing fails without it.
5. Save it as a custom machine preset.

## The three G-code blocks

> The comments inside the G-code are in Chinese. They are comments only and do not affect
> behavior.

### 1. Start G-code

What it does: resets the speed and flow multipliers → preheats the bed and both nozzles → homes
→ cleans both nozzles → waits for bed temperature → probes Z → purges → starts printing.
Dual-nozzle jobs also clean the right nozzle; single-nozzle jobs skip it automatically.

```gcode
; Model: Snapmaker Artisan ({nozzle_diameter[0]}/{nozzle_diameter[1]})
; Features: G1030|G1029(E)

M220 S100
M221 T0 S100
M221 T1 S100
M900 T0 K0
M900 T1 K0

; ---------- 1. 热床 + 双嘴预热 ----------
M140 S{bed_temperature_initial_layer_single}
{if first_layer_print_min[0] >= 70 && first_layer_print_max[0] <= 330 && first_layer_print_min[1] >= 70 && first_layer_print_max[1] <= 330}
M140 P0 R{bed_temperature_initial_layer_single}
{else}
M140 R{bed_temperature_initial_layer_single}
{endif}
M104 T0 S{nozzle_temperature_initial_layer[initial_extruder]}
{if is_extruder_used[1]}M104 T1 S{nozzle_temperature_initial_layer[initial_extruder]}{endif}

; ---------- 2. 归零 ----------
;FS_EVENT 1 PREP STAGE id=HOMING
G28 O
M420 S0

; ---------- 3. 磨嘴 ----------
;FS_EVENT 1 PREP STAGE id=SCRUB_L tool=0 est=2.0
T0
G0 X128.5 Y0 F6000
G1030
{if is_extruder_used[1]}
;FS_EVENT 1 PREP STAGE id=SCRUB_R tool=1 est=2.0
T1
G0 X228.5 Y0 F6000
G1030
{endif}

; ---------- 4. 等床温 ----------
;FS_EVENT 1 PREP STAGE id=BED
{if first_layer_print_min[0] >= 70 && first_layer_print_max[0] <= 330 && first_layer_print_min[1] >= 70 && first_layer_print_max[1] <= 330}
M190 P0 R{bed_temperature_initial_layer_single}
{else}
M190 R{bed_temperature_initial_layer_single}
{endif}
M109 R140
M83
G0 X200 Y200 F6000
G0 Z30 F6000

; ---------- 5. 探 Z - 恢复补偿 - 设打印温 ----------
;FS_EVENT 1 PREP STAGE id=PROBE est=1.0
{if is_extruder_used[0]}
  {if is_extruder_used[1]}G1029 E3 S3 W1{else}G1029 E1 S3 W1{endif}
{else}
  G1029 E2 S3 W1
{endif}
M420 S1
{if is_extruder_used[0]}M104 T0 S{nozzle_temperature_initial_layer[initial_extruder]}{else}M104 T0 S0{endif}
{if is_extruder_used[1]}M104 T1 S{nozzle_temperature_initial_layer[initial_extruder]}{else}M104 T1 S0{endif}

; ---------- 6. 排料 ----------
;FS_EVENT 1 PREP STAGE id=PURGE
{if is_extruder_used[0] && initial_extruder != 0}
T0
G0 X106 Y0 F6000
G0 Z8 F2400
M104 T0 S{nozzle_temperature_initial_layer[0]}
M109 S{nozzle_temperature_initial_layer[0]} C3 W1
G0 Z0.20 F600
G92 E0
G1 E{(is_nil(filament_retraction_length[0]) ? retraction_length[0] : filament_retraction_length[0]) + 3.8} F120
G92 E0
G1 X201 E5.53 F1200
G0 Y0.6
G1 X106 E5.53
G0 Y1.2
G1 X201 E5.53
G0 Y1.8
G1 X106 E5.53
G92 E0
G1 E-0.8 F2000
G92 E0
G0 Z2.00 F600
G0 X106 F3000
G0 Z5 F600
G1 E0.8 F1200
G92 E0
M104 T0 S{temperature_vitrification[0]}
{endif}
{if is_extruder_used[1] && initial_extruder != 1}
T1
G0 X204 Y0 F6000
G0 Z8 F2400
M104 T1 S{nozzle_temperature_initial_layer[1]}
M109 S{nozzle_temperature_initial_layer[1]} C3 W1
G0 Z0.20 F600
G92 E0
G1 E{(is_nil(filament_retraction_length[1]) ? retraction_length[1] : filament_retraction_length[1]) + 3.8} F120
G92 E0
G1 X299 E5.53 F1200
G0 Y0.6
G1 X204 E5.53
G0 Y1.2
G1 X299 E5.53
G0 Y1.8
G1 X204 E5.53
G92 E0
G1 E-0.8 F2000
G92 E0
G0 Z2.00 F600
G0 X204 F3000
G0 Z5 F600
G1 E0.8 F1200
G92 E0
M104 T1 S{temperature_vitrification[1]}
{endif}

; ---------- 7. 初始嘴排料 ----------
T[initial_extruder]
G0 X{(initial_extruder == 0) ? 106 : 204} Y0 F6000
G0 Z8 F2400
M104 T[initial_extruder] S{nozzle_temperature_initial_layer[initial_extruder]}
M109 S{nozzle_temperature_initial_layer[initial_extruder]} C3 W1
G0 Z0.20 F600
G92 E0
G1 E{(is_nil(filament_retraction_length[initial_extruder]) ? retraction_length[initial_extruder] : filament_retraction_length[initial_extruder]) + 3.8} F120
G92 E0
G1 X{(initial_extruder == 0) ? 201 : 299} E5.53 F1200
G0 Y0.6
G1 X{(initial_extruder == 0) ? 106 : 204} E5.53
G0 Y1.2
G1 X{(initial_extruder == 0) ? 201 : 299} E5.53
G0 Y1.8
G1 X{(initial_extruder == 0) ? 106 : 204} E5.53
G92 E0
G1 E-0.8 F2000
G92 E0
G0 Z2.00 F600
G0 X{(initial_extruder == 0) ? 106 : 204} F3000
G0 Z5 F600
G1 E0.8 F1200
G92 E0

;FS_EVENT 1 PREP CLEAR
; ---------- 8. ready ----------
```

### 2. End G-code

What it does: turns the fans back on for a cooled lift → retracts → turns off the heaters →
lifts to clearance → turns the fans off → releases X and Y only.

```gcode
; A400 END
G92 E0

; ---------- 1. 恢复风扇 ----------
M106 P0 S255
M106 P1 S255

; ---------- 2. 收料 ----------
G1 E-0.8 F1800
G0 Z{(max_layer_z + 2.0) < 400 ? (max_layer_z + 2.0) : 400} F2400
G1 E-2 F1000

; ---------- 3. 关加热 ----------
M104 T0 S0
M104 T1 S0
M140 S0

; ---------- 4. 抬到净空 ----------
G0 Z{(max_layer_z + 10.0) < 400 ? (max_layer_z + 10.0) : 400} F2400

; ---------- 5. 关风扇 ----------
M107 P0
M107 P1
M220 S100
M221 T0 S100
M221 T1 S100

; ---------- 6. 只松 XY ----------
M84 X Y

;
; DON'T REMOVE these lines if you're using the smfix (https://github.com/macdylan/SMFix)
; min_x = [first_layer_print_min_0]
; min_y = [first_layer_print_min_1]
; max_x = [first_layer_print_max_0]
; max_y = [first_layer_print_max_1]
; max_z = [max_layer_z]
; total_layer_number = [layer_num]
;
```

### 3. Filament change / Tool change G-code

What it does: strong-cools the old nozzle → heats the new nozzle to temperature → lifts to the
change height → changes tool → turns off the old nozzle's fan. Unloading and loading are handled
by the slicer; this block doesn't touch extrusion accounting.

```gcode
{if layer_num >= 0 && previous_extruder != next_extruder}
M106 P{previous_extruder} S255
M104 T{next_extruder} S{new_filament_temp}
{if next_wipe_x > 0}G0 Z{layer_z + 1} F9000{endif}
{if next_wipe_x > 0}G0 X{next_wipe_x} Y{next_wipe_y} F12000{endif}
M109 T{next_extruder} C3 W1
T{next_extruder}
M107 P{previous_extruder}
{endif}
```

## What the screen shows when a print starts

After a job starts, the screen shows stage cards in order: **Homing → Nozzle cleaning → Bed
heating → Z probing → Purge**. Nozzle cleaning takes about 2–4 minutes per nozzle; this is
normal, so please don't stop it.

## FAQ

**How long does nozzle cleaning take?**
About 2–4 minutes per nozzle, 4–8 minutes for dual nozzles; waiting at the start of a print is
normal. A clean nozzle lets the Z sensor read the bed height more accurately.

**The screen says the right nozzle's optical sensor is triggered?**
That's the factory geometry of the parking position, not a fault. It usually stops showing after
calibration; if it appears frequently, check the hardware.

**The print aborts right after starting, error 19?**
Firmware and template mismatch: the template requires the Z-probe command with the `E` parameter.
Update to the preview firmware first.

**Does resume-after-power-loss replay the start G-code?**
No. It continues from the break point and doesn't rerun the start sequence.

**Will manual pasting still be needed later?**
No. Once the related Snapmaker Orca / OrcaSlicer features are merged and released, the machine
preset will include all three blocks, and you can slice as soon as you select the machine.

**Do I need all three blocks for single-color, single-nozzle prints?**
Yes. The template skips the steps it doesn't need based on which nozzles are actually used;
there's nothing to delete by hand.
