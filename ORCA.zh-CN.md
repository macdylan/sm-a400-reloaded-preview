# OrcaSlicer 配置与首次 FDM 打印准备

> 适用于预览版 **v4.0.0-preview.1** · 返回 [项目主页](README.zh-CN.md) ·
> 安装与回退见 [安装说明](INSTALL.zh-CN.md)

用这台机器打印 FDM 之前，有两件事必须先做：**在屏上完成 Z 轴偏移校准与热床调平**，
以及**在切片器里替换默认的起始 / 结束 / 换刀 G-code**。前者决定热床网格和 Z 基准是否有效，
后者决定每次起印会不会自动磨嘴、探 Z、排料。两件事都只需做一次，之后每个作业自动生效。

> **当前版本需要手动配置。** 这三段 G-code 会随 Snapmaker Orca 与 OrcaSlicer 的相关
> 功能合并发布后内置到机型预设里，届时无需再手动粘贴；在合并发布之前，请按本文操作。

## 目录

- [第一步：屏端校准（打印前必做，并注意顺序）](#第一步屏端校准打印前必做并注意顺序)
- [第二步：手动配置 OrcaSlicer](#第二步手动配置-orcaslicer)
- [三段 G-code](#三段-g-code)
- [起印时屏幕会显示什么](#起印时屏幕会显示什么)
- [常见问题](#常见问题)

## 第一步：屏端校准（打印前必做，并注意顺序）

| 顺序 | 做什么       | 入口                           | 为什么必须做                                                     |
| ---- | ------------ | ------------------------------ | ---------------------------------------------------------------- |
| 1    | Z 轴偏移校准 | 主页 → 校准中心 → Z 轴偏移校准 | 校准探针（传感器行程）基准；不准则后面的网格探测与首层高度都不准 |
| 2    | 热床调平     | 校准中心 → 热床调平            | 起印 G-code 依赖热床网格；网格无效时磨嘴与探 Z 会被固件直接拒绝  |

注意事项：

- 热床调平带预热保温，建议等流程完整走完，如果你觉得有把握，也可以终止保温并进入自动调平过程。
- 更换热端、喷嘴，或拆装过打印头之后，需要重做 Z 轴偏移校准。这通常需要 12~15 分钟，但是值得为完美打印而进行此项校准。
- 两项都完成后再开始第一次 FDM 打印。

## 第二步：手动配置 OrcaSlicer

以下为**当前版本的手动配置流程**，机型预设内置后可直接跳过本节。
推荐使用 **Snapmaker Orca**（内置 Artisan 机型与所需占位符）。上游 OrcaSlicer 缺少换刀
定位占位符，换刀段里的抬升与定位会被跳过。

1. 打开 Snapmaker Orca → 新增打印机 → 选择 **Snapmaker Artisan**。
2. 进入 **打印机设置 → 机器 G-code**。
3. 把下面三段分别粘贴进对应输入框：
   - **起始 G-code**
   - **结束 G-code**
   - **更换耗材 / 工具切换 G-code**
4. **必须设置** `standby_temperature_delta = -60`（材料设置里）。它决定换刀时旧喷嘴的
   保温温度，不设会切片报错。
5. 另存为自定义机器预设，以后直接选用即可。

## 三段 G-code

### 1. 起始 G-code

作用：复位倍率与流量 → 预热热床与双嘴 → 归零 → 磨嘴 → 等床温 → 探 Z → 排料 → 开打。
双嘴场景会自动多磨一次右嘴，单嘴场景自动跳过。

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

### 2. 结束 G-code

作用：重开风扇做有风抬升 → 收料 → 关加热 → 抬到净空 → 关风扇 → 只松 XY。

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

### 3. 更换耗材 / 工具切换 G-code

作用：给旧嘴强吹降温 → 新嘴升温到温 → 抬到换刀高度 → 换刀 → 关旧嘴风扇。
卸载与上料由切片器负责，这一段不碰挤出量记账。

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

## 起印时屏幕会显示什么

起印后屏幕会依次出现阶段卡：**归零 → 清理喷嘴 → 等热床 → 探 Z → 排料**。
磨嘴每个喷嘴通常需要 2–4 分钟，属正常流程，请不要中途停止。


## 常见问题

**磨嘴要多久？**
每个喷嘴约 2–4 分钟，双嘴约 4–8 分钟，起印等待属正常。干净的喷嘴会让 Z 轴传感器更准确的得到床面高度。



**屏幕提示右嘴光耦已触发？**
这是出厂几何决定的停机位状态，不是故障。通常在做完校准后不会被触发，如果频繁提示，请检查硬件。



**打印刚起就中止，错误码 19？**
固件与模板不匹配：模板要求带 `E` 参数的探 Z 指令。请先升级到预览版固件。



**断电续打会重放起始 G-code 吗？**
不会，会从断点继续，起印阶段不会重跑。



**以后还需要手动粘贴吗？**
不需要。等 Snapmaker Orca 与 OrcaSlicer 的相关功能合并并发布后，机型预设会自带这三段，
选中机型即可直接切片。



**只打单色单嘴，也要贴全部三段吗？**
要。模板内部会按实际使用的喷嘴自动跳过不需要的步骤，不需要手动删改。
