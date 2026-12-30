# GELLO 遥操支架 | GELLO Teleoperation Stand

一款用于 GELLO（UR5 版本）遥操作**主臂**闲置时桌面放置的 3D 打印一体式双柱支架。支架不参与机器人控制，可在不用主臂时承托连杆和腕部，使手柄与连杆离开桌面。

![GELLO 主臂放在实际打印的支架上](printed-stand.jpg)

## 两个支撑位置

| 部分 | 用途 | 实际接触面距桌面 |
| --- | --- | ---: |
| ① 手腕舵机支撑柱（平顶） | 承托末端手柄/夹爪附近的腕部舵机壳体，避开线缆和活动部件；顶部平面为 20 × 20 mm | 210 mm |
| ② L3 连杆支撑柱（U 形托槽） | 承托 GELLO 主臂的 L3 连杆，槽面与原支撑轮廓保持一致 | 240 mm（托槽最低点） |
| 共用底座 | 连接两个支撑柱，形成一体式结构 | 厚 6 mm |

上述接触高度均从桌面（底板最下面，Z=0）测量，**包含底座厚度**。②号托槽的两侧唇缘最高点为 251.26 mm，不是 240 mm。两个接触面中心横向偏移 60 mm、纵向偏移 120 mm。底板外廓 139 × 171 mm，采用收窄设计。

![接触高度和中心距尺寸图](dimensions.png)

## 下载与打印

- [STL 打印文件（毫米单位）](GELLO-Stand-Wrist210-SaddleContact240.stl)
- 打印方向：底面平放于打印板，不要整体缩放，以免改变支撑高度和间距。
- 实际切片参考：Bambu Lab A1，0.4 mm 喷嘴，PLA，0.2 mm 层高，3 层壁，20% 螺旋体（Gyroid）填充，5 mm 外侧 Brim，不开启额外支撑。一次切片估算为 192.24 g、6 小时 39 分钟；实际用料及耗时随切片与耗材设置变化。
- 打印前确认切片软件支持模型的高度；该版最大高度为 251.26 mm。打印后先试放、确认配合及稳定性，避免压住线缆、输出盘或运动件。

## 使用范围

这是为 GELLO 手动操作主臂设计的桌面放置架（不是实际 UR5 工业机械臂的承重支架），未经额定载荷或抗倾覆测试。不同版本的 GELLO、安装姿态及桌面高度可能不同，请按实际硬件核对接触尺寸。操作机器人前应将主臂从支架上取下。

## English summary

A compact one-piece parking stand for the GELLO UR5-style teleoperation leader arm. The flat 20 × 20 mm pad supports the wrist/gripper-side servo housing at 210 mm above the table. The U-shaped cradle supports the L3 link at a trough-bottom height of 240 mm; its highest lip reaches 251.26 mm. Both heights include the 6 mm base. Center offsets are 60 mm (lateral) and 120 mm (longitudinal). The STL is in millimetres. This is an un-rated rest for the leader arm, not for supporting an industrial UR5 robot.

## 相关项目

- [GELLO 原版机械结构](https://github.com/wuphilipp/gello_mechanical)
- [GELLO 控制软件](https://github.com/wuphilipp/gello_software)

本支架是独立配件，并非 GELLO 官方发布的零部件。
