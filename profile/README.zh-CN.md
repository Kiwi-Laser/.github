# Kiwilaser – Pandora Box 街机盒子的自定义固件

[English](https://github.com/Kiwi-Laser/.github/blob/main/profile/README.md) · [Español](https://github.com/Kiwi-Laser/.github/blob/main/profile/README.es.md) · **中文** · [Русский](https://github.com/Kiwi-Laser/.github/blob/main/profile/README.ru.md)

<p align="center"><b>Kiwi Laser 由一位像激光一样专注的 Kiwi 制作，目标是改进基于 Linux 的 Pandora 盒子。</b></p>
<p align="center"><a href="https://github.com/Kiwi-Laser/installer/blob/main/WALKTHROUGH.zh-CN.md"><b>&#9654; 从这里开始：带图片的分步指南（Windows）</b></a></p>

**Kiwilaser 是一个开源自定义固件（CFW），适用于采用 Rockchip RK3128 处理器、基于 Linux 的 Pandora Box 街机盒子。**

它从自己的 SD 卡或 U 盘启动，取代您的原始卡，并带来 EmulationStation、RetroArch、街机模拟等更多功能。
在找 Pandora Box 的**越狱**方法？它能完成同样的事，而且您的原始卡不会有任何改动：把它放回去，盒子就和以前一样。

兼容部分 Pandora Saga DX、Pandora Box DX 和 Pandora Box CX 机型。[查看完整列表](#supported-pandoras-box-models)。

**[分步指南](https://github.com/Kiwi-Laser/installer/blob/main/WALKTHROUGH.zh-CN.md)** · **[预览视频（抓取）](https://github.com/Kiwi-Laser/installer/blob/main/SCRAPING.zh-CN.md)** · **[通过网络复制游戏](https://github.com/Kiwi-Laser/installer/blob/main/NETWORK-FOLDER.zh-CN.md)** · **[下载](https://github.com/Kiwi-Laser/installer/releases)** · **[我的盒子受支持吗？](#supported-pandoras-box-models)** · **[移植游戏和模拟器](https://github.com/Kiwi-Laser/catalog)** · **[速度](#measured-speed-on-a-real-box)** · **[添加游戏](#how-to-add-games-to-a-pandora-box)** · **[操作](#controls-no-select-button-or-keyboard-needed)** · **[Xbox 手柄](#xbox-controller)** · **[帮助测试](#testers-wanted)** · **[常见问题](#faq)** · **[Discord](https://discord.gg/cmaTfVmf9S)**

[![Windows 上的 Kiwilaser 安装程序：第一页](https://raw.githubusercontent.com/Kiwi-Laser/installer/main/screenshots/windows-installer-welcome.png)](https://github.com/Kiwi-Laser/installer/blob/main/WALKTHROUGH.zh-CN.md)

> **正在寻找 Pandora Box CFW 测试者！** Kiwilaser 目前处于 **alpha（测试）阶段**，需要拥有兼容 Pandora 街机盒子的用户来帮助测试硬件兼容性并
> [报告错误](https://github.com/Kiwi-Laser/installer/issues)。可能还有不完善之处，请妥善保管您的原始卡。

💬 **有问题、反馈或测试报告？** 欢迎加入 **[Discord](https://discord.gg/cmaTfVmf9S)** 社区。

## 自定义固件带来什么

- **EmulationStation** 作为开始菜单，游戏按系统分类。支持搜索、收藏、最近玩过、视频预览，游戏还可以在开机时自动启动。
- **RetroArch 1.22.2**，最多 128 个模拟器，支持即时存档和回退，另有为这款盒子调校过的 **MAME 2010**。
- NES、SNES、Mega Drive、Neo Geo 和 C64 的独立模拟器，以及 OpenBOR。
- **[Store](https://github.com/Kiwi-Laser/catalog)**（商店），用于已经做好的卡，提供我们认为稳定的版本：
  - 移植游戏，例如 OpenTyrian、Prince of Persia、OpenJazz、OpenClaw、DOSBox 和 Amiberry。大多数需要您自己的游戏文件。
  - **Dreamcast** 模拟器 Reicast，用于您自己的游戏。[实测速度](#dreamcast-speed-reicast-emulator)。
  - recomp（重制游戏）：把街机游戏变成独立程序，在您的电脑上用您自己的 ROM 构建。**Killer Instinct 以 60 fps 运行且不跳帧**，还有 Killer Instinct 2 和多达 96 款 CPS-1、CPS-2 游戏。
  - 卡上所有内容的新版本。
- 提供适用于**普通显示器**（VGA、HDMI）或 **CRT 电视 / 15 kHz 街机显示器**的版本。CRT 版本尚未在真实 CRT 上测试。
- **80 多个系统**，从街机、NES、SNES、Mega Drive、PlayStation 到 Amiga、C64、DOS 和 MSX。每款游戏都可以选择模拟器。
- 适用于旋转屏幕的 **TATE 模式**，以及通过 USB 声卡输出声音。

<a id="measured-speed-on-a-real-box"></a>
## 真实盒子上的实测速度

在 Pandora Saga DX 5000 上以 640x480 测得。它的屏幕每秒刷新 59.5 次，因此对大多数游戏来说 59 到 60 fps 就是全速。其他受支持的盒子使用同样的 RK3128 芯片，但还没有人测过。

| 游戏 | 运行方式 | 实测 |
|---|---|---|
| Killer Instinct 1 和 2 | recomp | **全部 24 个场景 59.5 fps**，不跳帧。启动后的前 15 秒较慢 |
| 16 款 Capcom 游戏，包括 Alien vs. Predator、Cadillacs and Dinosaurs、Final Fight、Street Fighter II、The Punisher 和 X-Men: Children of the Atom | recomp | **59.6 fps**，每一帧都绘制 |
| Super Smash Bros.（Nintendo 64） | 移植 | 全部九个场景 **59.4 到 59.7 fps**，四名战士同屏 |
| Mario Kart 64 | 移植 | 一人和两人都是 **29.8 fps**，没有丢画面。这就是全速：每两次屏幕刷新出一张画面 |
| Marvel vs. Capcom 2 | 移植 | 平均 **59.3 fps**（街机版），**59.5 fps**（Dreamcast 版） |
| Street Fighter III: New Generation | 移植 | **全速**，个别场景切换时有短暂卡顿 |
| NBA Jam | 移植和 recomp | **54.7 fps**，6,600 张画面中丢 0 张，单人游戏。这就是全速：街机主板本身就是 54.7 |
| Metal Slug 1、2 和 5，The King of Fighters '98，Windjammers | Geolith，精确的 Neo Geo 模拟器 | **59.2 fps**，没有丢画面 |
| Turrican、The Chaos Engine、Lemmings | Amiberry（Amiga） | 游玩时**全速** |

**MAME 2010** 在处理器的第二个核心上绘制画面。它的原始速度（100 % 为全速）：Street Fighter II 381 %、The Simpsons 325 %、Metal Slug 184 %、Mortal Kombat II 168 %、NBA Jam 149 %。

**未达全速：** MAME 2010 中的 Golden Axe: The Revenge of Death Adder（约 90 %）。MAME 2010 认识约 8,800 个游戏集，只试过其中一小部分；3D 游戏可能较慢，在 MAME 0.139 中无法运行的游戏在这里也无法运行。

<a id="dreamcast-speed-reicast-emulator"></a>
### Dreamcast 速度（Reicast 模拟器）

Dreamcast 游戏在 Reicast 中运行，来自 [Store](https://github.com/Kiwi-Laser/catalog)。需要您自己的游戏和自己的 BIOS 文件。2026 年 12 月 30 日在同一台 Pandora Saga DX 5000 上以 640x480 测得：

| 游戏 | 速度（100 % = 与主机相同） | 每秒显示的画面数 |
|---|---|---|
| Marvel vs. Capcom 2 | **99 到 100 %** | 战斗中 59 到 60 |
| Space Channel 5 | 第一关 **99 到 100 %**，短暂降到 94 % | 28 到 30，游戏本身只产生 30 |
| Soulcalibur | **99 到 100 %** | 战斗中 48 到 55（满值 60），多数是 48 |
| Jet Set Radio | **99 到 100 %** | 游玩时 29 到 30，即游戏产生的全部 |
| Crazy Taxi 2 | **99 到 100 %** | 驾驶时 41 到 60，多数约 51 |
| Sonic Adventure 2 | **98 到 100 %** | 第一关 36 到 40（满值 60） |
| Shenmue（第 1 张碟） | 房子里 **97 到 100 %**，开场最吃力的场景 83 到 92 % | 房子里 24 到 30 |
| Unreal Tournament | 一场比赛的大部分时间 **95 到 100 %**，最吃力的地方 80 到 90 % | 34 到 60 |

Marvel vs. Capcom 2、Space Channel 5 和 Unreal Tournament 用版本 [pandorydx-20261230-2](https://github.com/Poligraf/reicast-emulator/releases/tag/pandorydx-20261230-2) 测得，其他游戏用之前的版本。这个新版本让 Space Channel 5（之前 84 到 92 %）和 Unreal Tournament（之前在开阔地带 52 到 76 %）更快了。

在 100 % 时，游戏和声音以正确的速度运行。游戏很吃力时，有两件事会自动让它保持在这个速度：模拟器会省掉一些画面，但绝不连续两张；并且让主机的处理器少做一些工作，但不低于 70 %（菜单里的 KEEP FULL SPEED）。Shenmue 的街道尚未测量。这些都是短时间测试，每款游戏的游玩时间不到一分钟。其他游戏尚未测量，其中一些会更慢。

## 如何在 Pandora's Box 上安装自定义固件

1. 把盒子的原始 SD 卡和一张空卡（或 U 盘）插入电脑。
2. [下载 **Kiwilaser Installer**](https://github.com/Kiwi-Laser/installer/releases)（Windows 10/11 或 Linux 版）并运行。
3. 回答几个问题。它会复制您的游戏并制作新卡。
4. 把原始卡从盒子里取出，插入 kiwilaser 卡，开机。

移植游戏、recomp 和新版本可以以后随时添加：把卡插入电脑，启动安装程序，选择 **Store**（对仍在运行
Pandory 的卡也适用）。在 Windows 上构建 recomp 需要 WSL，即 Microsoft 在 Windows 中提供的 Linux 部分。安装程序会为您设置；这里是
[Windows 会问什么，以及为什么](https://github.com/Kiwi-Laser/installer#what-windows-will-ask-you-and-why)（英文）。

<a id="how-to-add-games-to-a-pandora-box"></a>
## 如何给 Pandora Box 添加游戏

安装程序会复制您原始卡上的游戏。要添加自己的游戏，请把 kiwilaser 卡插入电脑，把文件复制到正确的文件夹，然后重新启动盒子。如果文件夹不存在，请新建。

您也可以把卡留在盒子里，[通过网络从 Windows 电脑复制游戏](https://github.com/Kiwi-Laser/installer/blob/main/NETWORK-FOLDER.zh-CN.md)。

| 游戏 | 卡上的文件夹 |
|---|---|
| 街机（MAME、FinalBurn） | `roms` 或 `roms_kiwilaser/arcade` |
| 街机，MAME 2010（0.139）游戏集 | `mame2010` |
| NES / Famicom | `roms_fc` |
| Super Nintendo（SNES） | `roms_sfc` |
| Mega Drive / Genesis | `roms_md` |
| PlayStation（PS1） | `roms_kiwilaser/psx` |
| Game Boy、Game Boy Color、Game Boy Advance | `roms_kiwilaser/gb`、`gbc`、`gba` |
| Master System、Game Gear | `roms_kiwilaser/mastersystem`、`gamegear` |
| PC Engine / TurboGrafx-16 | `roms_kiwilaser/pce` |
| Neo Geo | `roms_kiwilaser/neogeo` |
| Commodore 64、Amiga | `roms_kiwilaser/c64`、`amiga` |

有些系统还需要 BIOS 文件，例如 PlayStation、Amiga 和 Neo Geo。BIOS 文件放在 `roms_kiwilaser/bios`；`neogeo.zip` 也要放在您的 Neo Geo 游戏旁边。

带有文件类型和模拟器的完整列表，在卡上的 `kiwilaser/es/README.txt` 里，也可以在盒子上的 **Start > HELP** 查看。

<a id="controls-no-select-button-or-keyboard-needed"></a>
## 操作：不需要 Select 键或键盘

在 RetroArch 游戏中，**按住 Start**，然后按：

| 按键 | 作用 |
|---|---|
| 玩家 2 的 Start | 打开或关闭 RetroArch 菜单 |
| 1 | 快速存档 |
| 2 | 快速读档 |
| 3 | 回退，按住期间持续回退 |
| 4 | 退出游戏 |
| 5 / 6 | 上一个 / 下一个存档位 |

在街机游戏中，Start 同时也是投币。在 MAME 2010 中，两个 Start 键一起按会打开 MAME 自己的菜单。

**在开始菜单中：** 选择一款游戏，按按钮 1 并按住 Start，直到 **GAME OPTIONS** 打开。在那里您可以为这款游戏或整个系统选择模拟器、旋转画面（TATE）、加入收藏，或让游戏在开机时自动启动。

<a id="xbox-controller"></a>
### 用 USB 线连接 Xbox 手柄

Xbox 手柄无需任何设置即可使用，不需要机台上的摇杆和按键。**请用手柄选择游戏：** 这样它就是玩家 1，第二个手柄是玩家 2。

| Xbox 手柄 | 在游戏中 | 在开始菜单中 |
|---|---|---|
| 十字键或左摇杆 | 摇杆 | 移动 |
| A | 按钮 1 | 选择 |
| B | 按钮 2 | 返回 |
| X | 按钮 3 | |
| Y | 按钮 4 | |
| LB | 按钮 5 | 上一页 |
| RB | 按钮 6 | 下一页 |
| Start | Start，在街机游戏中同时投币 | 打开主菜单 |
| Back（View） | Select | |
| **Xbox 键** | **打开或关闭** RetroArch 或 MAME 2010 的**菜单** | |
| **同时按 Back + Start** | **退出游戏** | |

在 RetroArch 游戏中，您还可以**按住 Start**，再按 A（快速存档）、B（快速读档）、X（回退）、LB 或 RB（切换存档位）。

- **需要 EmulationStation v82 或更新版本。** 更新方法：把卡插入电脑，打开安装程序，选择 **Store**，安装 **EmulationStation, the menu**。
- 支持用 USB 线连接的 Xbox 360、Xbox One、Xbox Series 手柄和其他 XInput 手柄（例如许多 8BitDo 手柄）。不支持蓝牙，也不支持 Xbox One 和 Series 的无线适配器。
- 如果用机台按键选择游戏，在支持 3 至 4 人的游戏中，手柄是玩家 3 和玩家 4。
- 有些移植游戏有自己的菜单，对 Xbox 键没有反应。

已在 Pandora Saga DX 5000 上用 Xbox 360 手柄测试。其他手柄，以及 Xbox 键在 MAME 2010 中的作用，尚未测试。

<a id="testers-wanted"></a>
## 招募测试者

Kiwilaser 处于 **alpha（测试）阶段**。目前只确认了一台盒子：Pandora Saga DX 5000。下表中的其他每个型号都需要第一位测试者，这个人可以是您。

**最需要：** 任何 Pandora Box DX、CX 或 EX，其他 Saga DX，JAMMA 主板，CRT 电视或 15 kHz 街机显示器，以及能在 Windows 上构建 recomp 的人。

1. 用[安装程序](https://github.com/Kiwi-Laser/installer/releases)制作一张卡。您的原始卡只会被读取。
2. 用它启动盒子。试试菜单、按键、声音和几款游戏。
3. 在菜单中按 **Start**，选择 **SAVE LOG FOR SUPPORT**，等待 10 秒。关机，把卡插入电脑。
4. 在 [issue](https://github.com/Kiwi-Laser/installer/issues) 或 [Discord](https://discord.gg/cmaTfVmf9S) 中发布您盒子的名称、哪些可用、哪些不可用，并附上文件 `kiwilaser/es/kiwilaser-report.txt`。

报告里有您最近玩过的游戏名称，没有密码。Issue 是公开的。“一切正常”也是有用的报告：它会让您的盒子从“应该可用”变成“可用”。

<a id="supported-pandoras-box-models"></a>
## 受支持的 Pandora's Box 型号

商店用很多名称销售这些盒子，常带有游戏数量，如“2800 合 1”、“3000 合 1”或“5000 合 1”。名称和数量并不能确切告诉您里面是什么。
**检查您的盒子：** 把它的 SD 卡插入电脑，查看 `roms` 文件夹。如果有 `had.zip` 以及 `hadc.zip` 或 `hads.zip`，就是合适的盒子类型。

这些都是采用 RK3128 芯片的 Linux 盒子，其 SD 卡的 `roms` 文件夹中有 `had.zip` 和 `hadc.zip`（或 `hads.zip`）。

| 盒子 | 主板 / 固件日期 | 状态 |
|---|---|---|
| Pandora Saga DX 5000 |  | **可用**（已在真实盒子上测试） |
| Pandora Saga DX Plus (v1) |  | **应该可用**，尚未在真实盒子上测试 |
| Pandora Saga DX Plus (v2) |  | **应该可用**，尚未在真实盒子上测试 |
| Pandora Saga DX 2 Plus | RK3128 V1.1 | **应该可用**，尚未在真实盒子上测试 |
| Pandora Saga DX 516 Vertical |  | **应该可用**，尚未在真实盒子上测试 |
| Pandora Saga DX Special JAMMA |  | **应该可用**，尚未在真实盒子上测试 |
| Pandora Box DX (v1, 32 GB), 也叫 DX 1.1 | K6216, 2020 年 4 月 | **应该可用**，尚未在真实盒子上测试. C64 模拟器：需要 2026-12-30 或更新的版本，Store 里有 |
| Pandora Box DX 1.1 JAMMA |  | **应该可用**，尚未在真实盒子上测试 |
| Pandora Box DX 1.2 |  | **应该可用**，尚未在真实盒子上测试 |
| Pandora Box DX 1.3 (32 GB) | K6389, 2021 年 1 月 | **应该可用**，尚未在真实盒子上测试 |
| Pandora Box DX 1.3 / King of Air 2 (32 GB) | K6392, 2021 年 1 月 | **应该可用**，尚未在真实盒子上测试 |
| Pandora Box DX 1.3 Console Edition ("mini", 32 GB) | 2021 年 4 月 | **应该可用**，尚未在真实盒子上测试 |
| Pandora Box DX 1.4 JAMMA (v1, 32 GB) | K6392, 2021 年 7 月 | **应该可用**，尚未在真实盒子上测试 |
| Pandora Box DX 1.4 JAMMA (v2) |  | **应该可用**，尚未在真实盒子上测试 |
| Pandora Box DX 1.4 JAMMA (v3) |  | **应该可用**，尚未在真实盒子上测试 |
| Pandora Box DX 1.4 (v1) |  | **应该可用**，尚未在真实盒子上测试 |
| Pandora Box DX 1.4 (v2) |  | **应该可用**，尚未在真实盒子上测试 |
| Pandora Box EX |  | **应该可用**，尚未在真实盒子上测试 |
| Pandora Box CX 2800 | K6327, 2020 年 7 月 | **应该可用**，尚未在真实盒子上测试 |
| Pandora Box CX 1.2 |  | **应该可用**，尚未在真实盒子上测试 |

“应该可用”的意思是：安装程序能识别该盒子卡上的文件，并能据此制作 kiwilaser 卡。这只在电脑上检查过。您的原始卡不会被改动，所以随时可以回到原来的状态。
如果您有其中一款盒子，请[告诉我们](https://github.com/Kiwi-Laser/installer/issues)结果如何。

同一款盒子也可能搭载其他固件。安装程序会先检查您的卡：如果不认识这些文件，它不会写入任何内容，并会显示几行
内容，请把它们发到 [issue](https://github.com/Kiwi-Laser/installer/issues)，以便添加这款盒子。

**不支持**

- 基于 Android 的 Pandora 盒子，也没有添加计划：3D Saga、Saga EX2、Pandora Games 3D、3D WiFi、Treasure 3D、Key 7、Heroes 5、Box 9H、28S
- 使用其他系统的 Linux Pandora 盒子：Pandora 5S、6S、9、9D、11s Pro、12、X Plus、60S 3D、Saga 3333、Saga DX 3500、OS Austar L-01

## Pandora Box DX 或 Saga DX 的内部

读取自一台 Pandora Saga DX 5000。所有受支持的盒子使用同一款芯片。

| | |
|---|---|
| 芯片 | Rockchip RK3128：四个 ARM Cortex-A7 核心（32 位，带 NEON） |
| 图形 | ARM Mali-400，OpenGL ES 2.0。通常运行在 200 MHz；我们较新的 3D 移植游戏在游玩时会把它提高到 480 MHz |
| 内存 | 256 MB，游戏启动时约有 165 MB 可用 |
| 系统 | Linux 4.4、glibc 2.26、SDL 2.0.7 |
| 画面 | 我们在盒子上测试 640x480。1280x720 主要只在电脑上检查过 |

<a id="faq"></a>
## 常见问题

### 这是 Pandora's Box 的越狱吗？

它做的就是大多数人所说的越狱：让盒子运行其他软件，例如 RetroArch、EmulationStation 和移植游戏。通常的叫法是自定义固件，即 CFW。您的原始卡不会有任何改动，因为 Kiwilaser 从自己的 SD 卡或 U 盘启动。

### RetroArch 或 EmulationStation 能在 Pandora Box DX 上运行吗？

可以，只要您的盒子是[受支持的型号](#supported-pandoras-box-models)之一。kiwilaser 卡两者都有：EmulationStation 是开始菜单，RetroArch 带有多达 128 个模拟器。

### 它会改变或“变砖”我的 Pandora's Box 吗？

安装程序只读取您的原始 SD 卡，Kiwilaser 从另一张卡或 U 盘运行。要恢复原状，把原始卡放回去即可。它仍处于 alpha 阶段，所以请妥善保管那张卡。

### Pandora Box 能全速运行 Killer Instinct 吗？

可以。使用 Store 里的 Killer Instinct recomp，它以 60 fps 运行且不跳帧：我们在两款游戏的全部 24 个场景中测得 59.5 fps，即屏幕的刷新率。您需要自己的 `kinst.zip` 和 `kinst.chd`，由安装程序在您的电脑上构建游戏。

### 我的 Pandora Box 是 Linux 还是 Android？

在电脑上查看它的 SD 卡。如果 `roms` 文件夹里有 `had.zip` 以及 `hadc.zip` 或 `hads.zip`，它就是 Kiwilaser 所针对的那类 Linux 盒子。Android 盒子，例如 3D Saga、Saga EX2 和 Box 9H，不受支持。

### 我的 Pandora Box SD 卡坏了。Kiwilaser 能替代它吗？

没有原始文件就不行。安装程序需要您自己卡上的固件文件，并且不包含这些文件。电脑文件夹里那张卡的文件副本也可以，所以请趁卡还能用时做好这个副本。

### 卡或 U 盘必须是 FAT32 吗？可以用 USB 吗？

两者都可以。安装程序可以帮您格式化卡或 U 盘，容量超过 32 GB 也可以。这会清空它。从 USB 启动时，请先取出原始 SD 卡：盒子会先读 SD 卡槽，再读 USB。

### 能在 CRT 或 JAMMA 街机柜上用吗？

有适用于 CRT 电视和 15 kHz 街机显示器的版本，但还没有人在真实 CRT 上测试过。这类卡只能用在 CRT 上，绝不要用在电脑显示器上，如果画面滚动或一直黑屏，请立即关机。上表中有几款 JAMMA 主板标为“应该可用”。非常欢迎测试者。

### 在已经运行 Pandory 的卡上能用吗？

可以，前提是受支持的盒子。如果 Pandory 已经修改了您的卡，安装程序不会使用被修改的文件，而是从那张卡上的备份中取您盒子的原始文件。Store 也可以更新仍在运行 Pandory 的卡。

### 第一次启动时屏幕一直黑屏。是坏了吗？

请等大约一分钟。第一次启动一张游戏很多的卡时，菜单要读取所有游戏。之后的启动只需几秒。

### MAME 显示一段文字，然后不继续了。怎么办？

那是 MAME 的法律声明，每款游戏第一次启动时都会显示。把摇杆先向左拨，再向右拨。

### 游戏可以在开机时自动启动吗？

可以。在那款游戏的 GAME OPTIONS 里把 **START AT BOOT** 设为开。退出游戏后会打开菜单。想跳过一次，开机时按住 Start。

### 有 RetroAchievements 吗？

它们内置于 RetroArch，默认关闭。在 RetroArch 的 Settings > Achievements 中开启。盒子需要网络连接才能使用。

### 包含游戏或 ROM 吗？

不包含任何商业游戏。您使用自己卡上的游戏和自己的文件。

## 没有游戏，没有 ROM

这里没有任何商业游戏，也没有盒子厂商的固件。您使用自己卡上的文件。Kiwilaser 是一个社区项目，并非由这些盒子的制造商或销售商制作或支持。

## 致谢

盒子固件文件中的启动钩子基于 Team Pandory 的 `dxrepack`，并有我们自己的修改。2027 年之前制作的卡还使用基于其 `dxnative` 的启动器。谢谢！

## 许可证

Kiwilaser 自己的代码采用 [GNU General Public License v3.0](https://github.com/Kiwi-Laser/installer/blob/main/LICENSE)（GPL-3.0）许可。模拟器、移植游戏和其他第三方软件保留各自的许可证。
