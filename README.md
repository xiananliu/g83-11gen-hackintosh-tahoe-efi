# g83-11gen-hackintosh-tahoe-efi

> **本机的黑苹果方案被 B 站 UP 主「老张是大佬」点名**（见下图，字幕里的群友五菱宏光s 就是我），在此存个纪念：一个垃圾佬 DIY 的完整成果。
>
> ![老张点名的五菱宏光s](docs/laozhang-mention.jpeg)

东芝 dynabook G83/HS（11 代 Tiger Lake）黑苹果 EFI，支持 macOS Sequoia（15.8.x）与 macOS Tahoe（26.7+）。基于 OpenCore 1.0.8 RELEASE。

**仓库 main 分支**已更新 Dynabook WhateverXe 0.9.0、S0ixStandby 0.10.23、ForbiddenItlwm 0.8.0-alpha.2 和 BTLEAdvFixup 0.9.15。下载的 [1.5.4 发布包](https://github.com/xiananliu/g83-11gen-hackintosh-tahoe-efi/releases/tag/1.5.4) 对应 [1.5.4 更新说明](docs/releases/1.5.4.md)。

## 1. 最低系统要求

本 EFI 同时支持两个系统版本（ForbiddenItlwm、BTLEAdvFixup 和 SimpleHDA 按内核版本加载）：

| 系统 | 版本 |
|------|------|
| macOS Sequoia | 15.8.x |
| macOS Tahoe | 26.7 或更新 |

- Tahoe：WhateverXe 要求 26.7+。本机旧版 EFI 已在 26.7.2 验证。
- Sequoia：1.5.2 已在 macOS 15.8.2 验证，用户在 15.8.3 分别验证了 1.5.3 的两项修复。
- OpenCore 1.0.8 RELEASE 或等价版本

## 2. 机型信息

| 项目 | 值 |
|------|-----|
| 机器 | Toshiba dynabook G83/HS（Tiger Lake U 笔记本） |
| CPU | Intel Core i5-1135G7 |
| 核显 | Iris Xe 80EU（`0x9A49`），WhateverXe + Lilu 注入驱动 |
| 网卡 | Intel Wi-Fi 6 + 蓝牙 + 有线 |
| 声卡 | Realtek ALC257 |
| SMBIOS | MacBookPro16,2 |
| 系统 | macOS Sequoia 15.8.x / Tahoe 26.x |

不适配其他机型的部分（SSDT / USB 定制表 / WEX 参数）请按需自行调整。

## 3. 正常功能

| 功能 | 状态 | 说明 |
|------|------|------|
| Wi-Fi | ✅ | ForbiddenItlwm 0.8.0-alpha.2（预发布版）。0.7.0-beta.4 已在本机验证联网和唤醒后重连，新版待复测。 |
| 蓝牙 | ✅ | IntelBluetoothFirmware 2.5.4、BlueToolFixup 和 BTLEAdvFixup 0.9.15。 |
| AirDrop | ✅ | 已验证 `awdl0` 启动和蓝牙补丁挂钩，双向传文件待实测。 |
| 有线网卡 | ✅ | IntelMausi |
| USB | ✅ | USBToolBox + UTBMap 定制端口表 |
| TF（microSD）卡槽 | ✅ | Realtek RTS522A（`10ec:522a`），1.4.8 更新为 `RealtekCardReader.kext` 0.9.8，以改善睡眠期间的稳定性。1.4.9 启用 RealtekCardReaderFriend 1.0.5，让“系统信息”正常显示内置读卡器。旧版已实测插卡识别与挂载。当前睡眠设置已验证驱动加载时可进入深度待机，插卡读写待复测。 |
| 内屏（息屏）唤醒 | ✅ | 旧版已验证熄屏恢复，1.5.2 的长时间熄屏场景待复测。 |
| 睡眠唤醒 | ✅ | 1.5.2 已在 Sequoia 15.8.2 验证电池合盖睡眠和唤醒。用户在 15.8.3 上移除 `-s0ixwifipm` 后，连续两次开盖空闲睡眠均正常唤醒。 |
| 内屏亮度 | ✅ | 已修复开局亮度偏低 |
| `Fn` 亮度快捷键 | ✅ | BrightnessKeys |
| 声卡（扬声器 / 耳机） | ✅ | ALC257 |
| 电池状态 | ✅ | SMCBatteryManager |
| GPU 加速（Metal） | ✅ | WhateverXe 注入驱动 |
| H.264 / HEVC 硬解 | ✅ | 核显媒体引擎 |
| 外接 HDMI 4K@60Hz | ✅ | 旧版已验证；1.5.2 未复测。 |
| 摄像头 | ✅ | 内置摄像头 |
| 内置麦克风 | ✅ | TGLDmic，系统显示为 Internal Microphone (TGLDmic) |
| 外接 Type-C 扩展坞视频输出 | ✅ | 实测 4K@30Hz |

## 4. 已知问题

| 问题 | 现状 / 处理 |
|------|------------|
| 浏览器播放部分在线视频偶尔导致 GPU 卡死 | 1.4.0 已大幅降低发生频率，本机实测 App Store 未再卡死，腾讯会议摄像头正常。 |
| 深度待机 | G83/HS 的内部 SATA SSD 支持 DevSleep 时，`-s0ixsatadevslp` 可用于 SATA 深度省电。启用 RTS522A 读卡器驱动时，`s0ixltrignore=0x2` 在 Deep Idle 期间忽略对应的 `SOUTHPORT_B` 延迟要求并在唤醒后恢复。本机用旧版 Wi-Fi 驱动实测，保留读卡器驱动后电池合盖 16 分 48 秒，`SLP_S0` 为 99.1%。新版 Wi-Fi 驱动下的待机表现待复测。见 [S0ixStandby #30](https://github.com/labrouss/S0ixStandby/issues/30#issuecomment-8032149757)。 |
| 扩展设备唤醒 | 为减少异常自动唤醒，部分扩展设备的唤醒能力受到限制；建议优先使用电源键唤醒。 |

## 5. WEX（WhateverXe）改进点

本版使用 [Dynabook WhateverXe 0.9.0 移植版](https://github.com/xiananliu/wex-modified-edition/releases/tag/0.9.0)，配套 WhateverXe Graphics 0.4.6。下表列出 Dynabook G83 的显示修正。

| 解决的问题 | 启动参数 |
|-----------|---------|
| 原生 HDMI 的 4K@60Hz 模式无法选择，或输出时周期性黑闪 | `-wex-hdmi-clock600` 和 `-wex-hdmi-scdc-write`，一起启用 |
| 驱动接管时因异常显示时钟导致内屏黑屏 | `-wex-cdclk-sanitize` |
| Tiger Lake 内屏使用 eDP 速率表时，驱动接管后黑屏 | 0.9.0 会自动为符合条件的内屏使用速率表 |
| 开机亮度偏低 | `-wex-blfix` |

本版采用上游的显示省电状态恢复。从旧版升级时，如果曾手动启用 `-wex-dcoff`，可移除该参数。

## 6. 使用说明

1. 用磁盘工具（或 `diskutil mount diskXs1`）挂载 EFI 分区，把本仓库的 `EFI` 覆盖过去（机器自带的 Windows 引导目录可保留不动）。
2. BIOS 设置：关闭 **Secure Boot**即可启动（其他项保持默认）。
3. **三码替换（必做一次）**。发布版中 `PlatformInfo → Generic` 的 `SystemSerialNumber`、`MLB` 和 `SystemUUID` 留空，`ROM` 使用全零占位。升级时填入自己的原值。首次安装可用 [GenSMBIOS](https://github.com/corpnewt/GenSMBIOS) 选择 `MacBookPro16,2` 生成。
4. **安装核显运行组件（必装）**：进入 macOS 后，安装与本 EFI 配套的 [WhateverXe-Graphics-0.4.6.pkg](https://github.com/b00t0x/WhateverXe-Graphics/releases/download/v0.4.6/WhateverXe-Graphics-0.4.6.pkg)，然后重启。从 Graphics 0.4.5 升级到 0.4.6。EFI 已包含 AMFIAnchor 和 Injector，从旧版合并配置时请移除旧 AMFIPass Mod 的加载项，保持新组件启用。
5. **安装内置麦克风组件（必装）**：进入 macOS 后，下载并安装 [`TGLDmic-HAL-startup-fix.pkg`](https://github.com/xiananliu/TGLDmic-HAL-Fix/releases/download/hal-startup-fix-1/TGLDmic-HAL-startup-fix.pkg)。修正版会等内核驱动就绪后再向 Core Audio 注册麦克风，针对开机后输入设备偶尔不出现的问题。如果之前装过原版，直接安装修正版即可替换。安装后重启，在“系统设置 → 声音 → 输入”选择 **Internal Microphone (TGLDmic)**。若 macOS 阻止打开安装包，请在“隐私与安全性”中允许，或在 Finder 中右键选择“打开”。
6. **恢复旧版关闭的睡眠**。更新 EFI 并重启后，如果之前按旧版说明关闭过睡眠，请在终端按需恢复。
   - `sudo pmset -a disablesleep 0` 解除系统睡眠禁用，恢复苹果菜单手动睡眠和合盖睡眠。
   - 旧版的 `sleep 0` 关闭了空闲自动睡眠。若也想恢复自动睡眠，可执行 `sudo pmset -a sleep 1`，为电池和接电模式启用空闲睡眠计时。也可以用 `-b`（电池）或 `-c`（接电）单独设置。
   - `hibernatemode` 保持为 `0` 即可，旧版已设过的用户无需重复执行。这个值关闭写盘休眠，Deep Idle 仍可用。

   本版睡眠和唤醒参数见 `config.plist` 的 `NVRAM → Add → boot-args`。AirDrop 使用 `-btleadv` 和对应系统的 BTLEAdvFixup，`IntelBTPatcher.kext` 在配置中停用。

## 7. 关联项目

| 项目 | 说明 |
|------|------|
| [OpenCore](https://github.com/acidanthera/OpenCorePkg) | 引导程序（本仓库用 1.0.8 RELEASE） |
| [Lilu](https://github.com/acidanthera/Lilu) | 内核补丁框架 |
| [AMFIAnchor](https://github.com/b00t0x/AMFIAnchor) | 核显组件签名信任（0.1.2 + Injector 1.0.0；许可见 [LICENSE](docs/AMFIAnchor/LICENSE.txt)） |
| [WhateverXe](https://github.com/b00t0x/WhateverXe) | 本机核显驱动的上游（BSD-3-Clause，本仓库 LICENSE 继承其许可体系） |
| [WhateverXe Graphics](https://github.com/b00t0x/WhateverXe-Graphics) | 核显运行组件（首次进系统必装，见使用说明第 4 条） |
| [wex-modified-edition](https://github.com/xiananliu/wex-modified-edition) | 本机使用的 WhateverXe 下游修改版（驱动改进细节见其 README） |
| [VirtualSMC](https://github.com/acidanthera/VirtualSMC) | SMC 模拟（含电池/传感器插件） |
| [S0ixStandby](https://github.com/labrouss/S0ixStandby/releases/tag/v0.10.23) / DeepIdleInputWake | Deep Idle 睡眠与唤醒（S0ixStandby 0.10.23、DeepIdleInputWake 1.1.1） |
| [AppleALC](https://github.com/acidanthera/AppleALC) | 声卡驱动 |
| [SimpleHDA](https://github.com/laobamac/SimpleHDA/releases/tag/v1.0.3) | macOS Tahoe 原版 AppleHDA 恢复插件（1.0.3，仅在对应系统加载） |
| [TGLDmic](https://github.com/labrouss/TGLDmic) | Tiger Lake 数字麦克风驱动（BSD-3-Clause；版权归 labrouss 与 TGLDmic contributors；EFI 内含 kext，系统内需安装 HAL pkg） |
| [ForbiddenItlwm](https://github.com/retropineaple/ForbiddenItlwm/releases/tag/v0.8.0-alpha.2) / BTLEAdvFixup | Intel Wi-Fi 和 AirDrop 组件，按 Sequoia / Tahoe 选用各自构建。 |
| [IntelBluetoothFirmware](https://github.com/lshbluesky/IntelBluetoothFirmware/releases/tag/v2.5.4) | Intel 蓝牙固件加载器。 |
| [IntelMausi](https://github.com/acidanthera/IntelMausi) | Intel 有线网卡驱动 |
| [VoodooI2C](https://github.com/VoodooI2C/VoodooI2C) / [VoodooRMI](https://github.com/1Revenger1/VoodooRMI) / [VoodooPS2Controller](https://github.com/acidanthera/VoodooPS2) | 触摸板 / 键盘输入栈 |
| [USBToolBox](https://github.com/USBToolBox/kext) | USB 端口定制 |
| [BrightnessKeys](https://github.com/acidanthera/BrightnessKeys) | 亮度快捷键 |
| [GenSMBIOS](https://github.com/corpnewt/GenSMBIOS) | 三码生成工具（使用说明第 3 条用到） |

本仓库许可见 [LICENSE](LICENSE)（BSD-3-Clause）；仓库内 OpenCore / kext 等二进制组件版权仍归各自上游。TGLDmic 内嵌 SOF 固件另适用 Intel 许可，见 [LICENCE.Intel](docs/TGLDmic/LICENCE.Intel)。本版新增驱动的许可证及对应源码见 [第三方组件说明](EFI/ThirdPartyLicenses/README.md)。

## 8. 版本与更新

`main` 上更新 `VERSION` 后会自动打 tag 并发布到 [Releases](https://github.com/xiananliu/g83-11gen-hackintosh-tahoe-efi/releases)（附打包好的 EFI zip 与校验文件），变更见各 release 说明与提交记录。
