# GELLO Teleoperation Stand · GELLO 遥操支架

**English | [中文](#中文)**

A compact, one-piece 3D-printable parking stand for the GELLO UR5-style **leader arm**, with two contact supports for the wrist servo and L3 link.

一款为 GELLO UR5 版遥操主臂设计的紧凑型一体式 3D 打印放置架，分别支撑手腕舵机和 L3 连杆。

**[⬇ Download printable STL / 下载打印模型](GELLO-Stand-Wrist210-SaddleContact240.stl)**

![Printed GELLO stand supporting the leader arm / GELLO 主臂支架实拍效果](printed-stand.jpg)

## English

### Design and support points

The stand holds the GELLO leader arm in a resting pose when it is not in use. It is a passive desktop accessory, not a control component.

| Part | Function | Contact height above table |
| :--- | :--- | ---: |
| **1. Wrist servo support** (flat top) | Supports the wrist/gripper-side servo housing, while keeping clear of cables and moving parts. The contact pad is 20 × 20 mm. | **210 mm** |
| **2. L3 link support** (U-shaped cradle) | Supports the L3 link of the leader arm. The original saddle contour is preserved. | **240 mm** (bottom of cradle) |
| Shared base | Joins both supports into a single piece. | 6 mm thick |

All heights are measured from the **table surface / bottom of the base (Z = 0)**, including base thickness. The highest point of support 2 is 251.26 mm (not 240 mm). The two contact centers are offset 60 mm laterally and 120 mm longitudinally. The compact base has a bounding footprint of 139 × 171 mm.

![Contact heights and horizontal offsets / 接触高度及中心距](dimensions.png)

### Download and print

- [Printable STL](GELLO-Stand-Wrist210-SaddleContact240.stl) — millimetres; print with the base flat on the build plate. Do not uniformly rescale, as that changes the contact heights and spacing.
- Slicer reference: Bambu Lab A1, 0.4 mm nozzle, PLA, 0.2 mm layer height, 3 walls, 20% gyroid infill, 5 mm outer brim, no additional supports.
- Slicer estimate for the above setup: 192.24 g of filament, 6 h 39 min. Actual time and material use depend on your settings and printer.
- Check that your printer can accommodate the 251.26 mm maximum height. Test the fit and stability before use, and keep cables, output horns and moving parts clear.

### Scope

This rest is for the manually operated GELLO leader arm, **not a load-bearing stand for an industrial UR5**. It has not been rated for load or tip-over resistance. GELLO variants and mounting poses may differ: verify dimensions against your hardware. Take the leader arm off the stand before teleoperation.

## 中文

### 设计与支撑位置

GELLO 遥操主臂不使用时，可将其放置在该桌面支架上。支架仅用于承托，不参与机械臂控制。

| 部分 | 用途 | 接触面距桌面 |
| :--- | :--- | ---: |
| **① 手腕舵机支撑柱（平顶）** | 承托末端手柄/夹爪附近的腕部舵机壳体，避免碰到线缆和运动部件；顶部接触面为 20 × 20 mm。 | **210 mm** |
| **② L3 连杆支撑柱（U 型托槽）** | 承托 GELLO 主臂的 L3 连杆，保留原托槽轮廓。 | **240 mm**（槽底） |
| 共用底座 | 连接两个支撑柱，形成一体式结构。 | 厚 6 mm |

高度统一从**桌面（底板最下面，Z = 0）**算起，包含底座厚度。②号托槽最高点为 251.26 mm，而不是 240 mm。两个接触面中心横向偏移 60 mm、纵向偏移 120 mm。底板外廓为 139 × 171 mm，采用斜向收窄设计。

### 下载与打印

- [STL 打印文件（毫米单位）](GELLO-Stand-Wrist210-SaddleContact240.stl)：底面平放在打印板上，不要整体缩放，以免改变支撑高度和间距。
- 切片参考：拓竹 A1、0.4 mm 喷嘴、PLA、0.2 mm 层高、3 层壁、20% 螺旋体（Gyroid）填充、5 mm 外侧 Brim、不开启额外支撑。
- 上述设置的切片估算：192.24 g 耗材，6 小时 39 分钟。实际耗时与耗材量以各自切片设置为准。
- 打印前确认设备支持 251.26 mm 最大高度；打印后先试放并检查稳定性，避免压住线缆、输出盘和运动件。

### 使用范围

本支架仅用于手动操控的 GELLO 主臂放置，**不能作为实际 UR5 工业机械臂的承重支架**。未经额定载荷或抗倾覆测试；不同 GELLO 版本与安装姿态可能不同，请按实际硬件核对尺寸。遥操前应将主臂从支架上取下。

## Related projects · 相关项目

- [GELLO Mechanical — 原版机械结构](https://github.com/wuphilipp/gello_mechanical)
- [GELLO Software — 控制软件](https://github.com/wuphilipp/gello_software)

Independent accessory; not an official GELLO release. 本支架是独立配件，并非 GELLO 官方发布的零部件。

## License · 开源许可

The stand design and original documentation are licensed under **[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)**. Sharing and adaptation, including commercial use, are permitted with appropriate attribution to JimChase24, a license link and indication of changes. Third-party material remains under its respective license. The real-world photograph is displayed for reference and excluded from this license.

支架设计及自制说明采用 **CC BY 4.0** 许可：允许分享和改造（包括商用），须适当署名 JimChase24、保留许可链接并注明修改。其他第三方材料仍适用各自许可，实拍照仅作展示，不在该设计许可内。详见 [LICENSE.md](LICENSE.md)。
