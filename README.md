# Project OASIS · 姿态识别与 VR 手套

[**打开离线图解（含完整视频）**](./Project_OASIS_姿态识别与VR手套图解.html) · [下载整个项目 ZIP](https://github.com/XIngJIuuu/project-oasis/archive/refs/heads/main.zip) · [LucidGloves 原版说明](LucidVR-76472c7/README.md)

[图解导航](#图解导航) · [视频章节](#视频章节) · [打印模型](#打印模型) · [固件源码](#固件源码) · [学习资料](#学习资料)

> **在 GitHub 上看视频**　先下载 ZIP 并解压，再用浏览器打开根目录的 `Project_OASIS_姿态识别与VR手套图解.html`。视频已内嵌，保留旁边的 `LucidVR-76472c7` 文件夹即可从图解打开模型和源码。GitHub 文件页无法直接运行这份交互图解。

## 图解导航

用本地 Markdown 阅读器打开 README 时，以下链接可定位到图解中的对应章节。在线浏览仓库时，可直接使用下方的模型、源码和外部资料链接。

| 想了解什么 | 图解入口 |
| --- | --- |
| 播放右手 WL 版装配演示 | [视频与选章菜单](./Project_OASIS_姿态识别与VR手套图解.html#film) |
| 手套、全身追踪、步态输入和 VR 场景怎样配合 | [系统组成与数据流](./Project_OASIS_姿态识别与VR手套图解.html#system) |
| 卷簧怎么挂、拉线怎么绕、卡滞怎么查 | [装配关键帧与故障排查](./Project_OASIS_姿态识别与VR手套图解.html#build) |
| 每只手需要多少打印件 | [零件数量与型号对照](./Project_OASIS_姿态识别与VR手套图解.html#parts) |
| 拖动五指读数，观察何时触发抓握、捏合和扳机 | [手势模拟与固件讲解](./Project_OASIS_姿态识别与VR手套图解.html#code) |
| 查找开发工具与项目文档 | [分类资料库](./Project_OASIS_姿态识别与VR手套图解.html#links) |

## 视频章节

[打开播放器](./Project_OASIS_姿态识别与VR手套图解.html#film)后，在「选章播放」中选择下表的章节。原片时长 **01:54**，无声，演示 LucidGloves V4 右手 WL 版的机械装配。

| 时间与章节 | 观察重点 | 对应资料 |
| --- | --- | --- |
| 00:00 五指力反馈 · 00:06 零件总览 | 先看五指布局，再看单个卷轮模块 | [打印件目录](LucidVR-76472c7/hardware/Prototype4) |
| 00:13 装上张紧器 · 00:20 卡住外端 | 轴槽留在外面，卷簧外端钩住侧窗 | [WL 张紧器](LucidVR-76472c7/hardware/Prototype4/Tensioner_WLPot.STL) |
| 00:28 逐圈盘入 · 00:38 挂入轴槽 | 本例从轴端看顺时针盘簧，内端挂入一字槽 | [卷簧固定点图解](./Project_OASIS_姿态识别与VR手套图解.html#build) |
| 00:46 穿孔打结 · 00:55 沿槽绕线 | 线结留在轮面，从线结面看逆时针绕线 | [绕线轮](LucidVR-76472c7/hardware/Prototype4/HapticSpool.STL) |
| 01:04 合上卷轮 · 01:10 穿出外罩 | 检查出线孔方向，轻拉后观察能否回卷 | [外罩](LucidVR-76472c7/hardware/Prototype4/SpoolCover_open.STL) |
| 01:16 装入滑座 · 01:23 安装舵机 | 拉线穿过导向环，离手检查舵盘能否完全释放 | [WL 滑座](LucidVR-76472c7/hardware/Prototype4/WLPotSlideHolder.STL) · [反馈代码](LucidVR-76472c7/firmware/lucidgloves-firmware/src/Controller/Haptics.cpp) |
| 01:30 安装底座 · 01:36 放置模块 | 拇指走斜轨，四指走直轨 | [右手底座](LucidVR-76472c7/hardware/Prototype4/RigidMount_rightHand.STL) |
| 01:43 分指走线 · 01:49 五指复核 | 断开力反馈，逐指检查是否独立收放 | [导向件](LucidVR-76472c7/hardware/Prototype3.1/Prot3.1_GuideNode.STL) · [指尖帽](LucidVR-76472c7/hardware/Prototype4/Prot4_EndCap.STL) |

## 打印模型

[全部硬件](LucidVR-76472c7/hardware) · [Prototype 4](LucidVR-76472c7/hardware/Prototype4) · [Prototype 3.1](LucidVR-76472c7/hardware/Prototype3.1) · [物料清单](https://github.com/LucidVR/lucidgloves/wiki/Parts-Lists) · [打印指南](https://github.com/LucidVR/lucidgloves/wiki/Parts-Printing-Guides)

按单只手列出数量。视频选用 **WL 张紧器、WL 滑座和右手底座**。同一行有多个型号时，按电位器、固定方式或左右手选配。

| 部件 | 每手数量 | STL 文件 |
| --- | --- | --- |
| 张紧器 | 5 | [WL](LucidVR-76472c7/hardware/Prototype4/Tensioner_WLPot.STL) · [GreenPot](LucidVR-76472c7/hardware/Prototype4/Tensioner_GreenPot.STL) |
| 卷轮与外罩 | 各 5 | [卷轮](LucidVR-76472c7/hardware/Prototype4/HapticSpool.STL) · [外罩](LucidVR-76472c7/hardware/Prototype4/SpoolCover_open.STL) |
| WL 固定座 | 选 WL 时 5 | [滑座](LucidVR-76472c7/hardware/Prototype4/WLPotSlideHolder.STL) · [弹性座](LucidVR-76472c7/hardware/Prototype4/WLPotElasticHolder.STL) |
| GreenPot 固定座 | 选 GreenPot 时 5 | [滑座](LucidVR-76472c7/hardware/Prototype4/GreenPotSlideHolder.STL) · [弹性座](LucidVR-76472c7/hardware/Prototype4/GreenPotElasticHolder.stl) |
| 手背底座 | 1 | [右手](LucidVR-76472c7/hardware/Prototype4/RigidMount_rightHand.STL) · [左手](LucidVR-76472c7/hardware/Prototype4/RigidMount_leftHand.STL) |
| 拉线导向件 | 至少 9 | [3.1 版导向件](LucidVR-76472c7/hardware/Prototype3.1/Prot3.1_GuideNode.STL)，四指各至少 2 个，拇指至少 1 个 |
| 指尖帽 | 5 | [4 版](LucidVR-76472c7/hardware/Prototype4/Prot4_EndCap.STL) · [3 版](LucidVR-76472c7/hardware/Prototype3.1/Prot3_EndCap.STL)，按指围调整 |
| 设备安装件 | 选用时 1 | [Quest 2](LucidVR-76472c7/hardware/Prototype4/Quest2_MountSlider.STL) · [Vive 3.0](LucidVR-76472c7/hardware/Prototype4/Vive3.0_MountSlider_v1.STL) |

## 固件源码

[固件目录](LucidVR-76472c7/firmware/lucidgloves-firmware) · [固件说明](LucidVR-76472c7/firmware/lucidgloves-firmware/README.md) · [Arduino 入口](LucidVR-76472c7/firmware/lucidgloves-firmware/lucidgloves-firmware.ino) · [基础配置](LucidVR-76472c7/firmware/lucidgloves-firmware/Config.h) · [高级配置](LucidVR-76472c7/firmware/lucidgloves-firmware/AdvancedConfig.h)

想看手势如何识别，可依次阅读 [输入校准](LucidVR-76472c7/firmware/lucidgloves-firmware/src/Controller/InputManager.cpp) → [手势判定](LucidVR-76472c7/firmware/lucidgloves-firmware/src/Controller/Gesture.cpp) → [数据编码](LucidVR-76472c7/firmware/lucidgloves-firmware/src/Encoding/AlphaEncoding.cpp)。想看接收反馈后舵机如何动作，从 [主循环](LucidVR-76472c7/firmware/lucidgloves-firmware/src/Main.cpp) 跳到 [力反馈](LucidVR-76472c7/firmware/lucidgloves-firmware/src/Controller/Haptics.cpp)。

| 模块 | 实现 | 声明 | 阅读重点 |
| --- | --- | --- | --- |
| 主循环 | [Main.cpp](LucidVR-76472c7/firmware/lucidgloves-firmware/src/Main.cpp) | [.h](LucidVR-76472c7/firmware/lucidgloves-firmware/src/Main.h) | 设备初始化、手势判断与数据收发 |
| 传感器输入 | [InputManager.cpp](LucidVR-76472c7/firmware/lucidgloves-firmware/src/Controller/InputManager.cpp) | [.h](LucidVR-76472c7/firmware/lucidgloves-firmware/src/Controller/InputManager.h) | 读取五指电位器、校准并映射弯曲值 |
| 手势识别 | [Gesture.cpp](LucidVR-76472c7/firmware/lucidgloves-firmware/src/Controller/Gesture.cpp) | [.h](LucidVR-76472c7/firmware/lucidgloves-firmware/src/Controller/Gesture.h) | 判断扳机、抓握与捏合 |
| 力反馈 | [Haptics.cpp](LucidVR-76472c7/firmware/lucidgloves-firmware/src/Controller/Haptics.cpp) | [.h](LucidVR-76472c7/firmware/lucidgloves-firmware/src/Controller/Haptics.h) | 把限位值换算成各指舵机角度 |
| Alpha 编码 | [AlphaEncoding.cpp](LucidVR-76472c7/firmware/lucidgloves-firmware/src/Encoding/AlphaEncoding.cpp) | [.h](LucidVR-76472c7/firmware/lucidgloves-firmware/src/Encoding/AlphaEncoding.h) | 查看五指字段 A–E 和手势标志 I、L、M |
| 旧版编码 | [LegacyEncoding.cpp](LucidVR-76472c7/firmware/lucidgloves-firmware/src/Encoding/LegacyEncoding.cpp) | [.h](LucidVR-76472c7/firmware/lucidgloves-firmware/src/Encoding/LegacyEncoding.h) | 对照旧版数据格式 |
| USB 串口 | [SerialCommunication.cpp](LucidVR-76472c7/firmware/lucidgloves-firmware/src/Communication/SerialCommunication.cpp) | [.h](LucidVR-76472c7/firmware/lucidgloves-firmware/src/Communication/SerialCommunication.h) | 查看串口初始化、发送和接收 |
| 蓝牙串口 | [BTSerialCommunication.cpp](LucidVR-76472c7/firmware/lucidgloves-firmware/src/Communication/BTSerialCommunication.cpp) | [.h](LucidVR-76472c7/firmware/lucidgloves-firmware/src/Communication/BTSerialCommunication.h) | 查看蓝牙串口实现 |
| Wi-Fi | [WIFISerialCommunication.cpp](LucidVR-76472c7/firmware/lucidgloves-firmware/src/Communication/WIFISerialCommunication.cpp) | [.h](LucidVR-76472c7/firmware/lucidgloves-firmware/src/Communication/WIFISerialCommunication.h) | 查看网络通信实现 |

公共接口与数据定义：[通信接口](LucidVR-76472c7/firmware/lucidgloves-firmware/src/Communication/ICommunication.h) · [编码接口](LucidVR-76472c7/firmware/lucidgloves-firmware/src/Encoding/IEncoding.h) · [数据结构](LucidVR-76472c7/firmware/lucidgloves-firmware/src/Util/DataStructs.h) · [配置常量](LucidVR-76472c7/firmware/lucidgloves-firmware/src/Util/ConfigUtils.h)

> 接线前核对 [Config.h](LucidVR-76472c7/firmware/lucidgloves-firmware/Config.h)。这份代码默认开启力反馈。ESP32 分支的中指输入和菜单键都用了 34，Nano 分支的 A 键和菜单键都用了 8。请按实际板型检查引脚分配。

## 学习资料

### LucidGloves 与 OpenGloves

- **项目与装配** · [主仓库](https://github.com/LucidVR/lucidgloves) · [中文说明](https://github.com/LucidVR/lucidgloves/blob/main/Readme_Languages/README_CN.md) · [制作 Wiki](https://github.com/LucidVR/lucidgloves/wiki) · [物料清单](https://github.com/LucidVR/lucidgloves/wiki/Parts-Lists) · [打印指南](https://github.com/LucidVR/lucidgloves/wiki/Parts-Printing-Guides)
- **原项目视频** · [Prototype 4 / 4.1](https://youtu.be/2yF-SJcg3zQ) · [Prototype 3 / 3.1](https://youtu.be/Qj4hqRKiy8g)
- **固件与驱动** · [固件设置](https://github.com/LucidVR/lucidgloves/wiki/Firmware-Setup-and-Customization-Tutorial) · [故障排查](https://github.com/LucidVR/lucidgloves/wiki/Firmware-Troubleshooting-Guide) · [OpenGloves 源码](https://github.com/LucidVR/opengloves-driver) · [Steam 下载页](https://store.steampowered.com/app/1574050/OpenGloves/)

### 全身追踪、步态与 VR 场景

- **SlimeVR** · [官方文档](https://docs.slimevr.dev/) · [DIY 追踪器](https://docs.slimevr.dev/diy/) · [Tracker ESP 固件](https://github.com/SlimeVR/SlimeVR-Tracker-ESP) · [GitHub 组织](https://github.com/SlimeVR)
- **移动平台参考** · [KAT VR](https://www.kat-vr.com/) · [Infinadeck](https://www.infinadeck.com/)
- **Unity 与 XR** · [Unity Learn](https://learn.unity.com/) · [Unity OpenXR 插件](https://docs.unity3d.com/Manual/com.unity.xr.openxr.html) · [OpenXR 官网](https://www.khronos.org/openxr/) · [OpenXR 1.1 规范](https://registry.khronos.org/OpenXR/specs/1.1/html/xrspec.html) · [SteamVR 开发资料](https://developer.valvesoftware.com/wiki/SteamVR)

### 电子、建模与开发工具

- **控制板与开发环境** · [Arduino](https://docs.arduino.cc/) · [ESP-IDF 中文文档](https://docs.espressif.com/projects/esp-idf/zh_CN/latest/esp32/) · [PlatformIO](https://docs.platformio.org/)
- **传感器与电路** · [Adafruit](https://learn.adafruit.com/) · [SparkFun](https://learn.sparkfun.com/) · [欧姆定律计算器](https://www.digikey.com/en/resources/conversion-calculators/conversion-calculator-ohms)
- **机械与电路板设计** · [FreeCAD](https://www.freecad.org/) · [KiCad](https://www.kicad.org/) · [Autodesk 教育资源](https://www.autodesk.com/education/edu-software/overview)
- **开发与协作** · [Pro Git 中文版](https://git-scm.com/book/zh/v2) · [GitHub 中文文档](https://docs.github.com/zh) · [OpenAI API 文档](https://platform.openai.com/docs/)

---

仓库中的 LucidGloves 模型和固件来自 [LucidVR](LucidVR-76472c7/README.md)，保留[原项目 MIT 许可证](LucidVR-76472c7/LICENSE)。外部项目链接按原资料收录，硬件选型请核对对应版本。

[返回图解导航](#图解导航)
