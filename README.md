# Hardware · 51 / STM32 / ESP32 嵌入式实战与硬件体检工具箱

从 51 点灯、STM32 外设课程到 ESP32 机械臂与共用嵌入式实验台，再把手中的 Linux 开发板、小主机做一次统一只读体检与横评。

`51 / STM32 / ESP32` · `SDCC / Keil C51 / PlatformIO` · `无板离线检查` · `Hardwire 只读诊断`

## 为什么整理这座硬件实战库

学单片机和做创客项目时，常见的问题不是缺一块开发板，而是资料和工具散落各处：课程例程不知道对应哪一课、换一块板就找不到接线与烧录记录、手头多台 Linux 开发板或小主机缺少统一的无侵入体检与对比方法。

这个仓库把三类高频工作放到同一个入口：

- **按板学习与复现**：51 课程源码、AT89S52 最小工程、STM32 逐章课程与综合项目、ESP32 双模机械臂控制器各自有清晰目录，拿起板子就能找到第一个可运行工程。
- **查接线、烧录与资产**：板卡接线、串口、下载器、芯片差异和历史体检记录集中维护，避免每次换板重新翻聊天记录。
- **统一只读硬件体检**：`hardwire` 在本机或通过 `--ssh` 对远程 Linux 板卡做只读采集，保存快照、对比前后状态并生成多板卡横评表格。

## 按目标开始与核心模块全景

| 你想做什么 | 从这里打开 | 你能拿到什么 |
| --- | --- | --- |
| 先学 51 单片机 | [51 工程目录](mcu/51/) · [整理课程](mcu/51/51_mcu/README.md) | 按课整理的 Keil C51 源码，以及原课程资料包 |
| 用 AT89S52 做最小点灯实验 | [AT89S52 + SDCC 工程](mcu/51/at89s52_blink_sdcc/README.md) | 独立最小工程、LED/数码管示例和烧录说明 |
| 系统学 STM32 | [STM32 学习指引](mcu/stm32/learning/学习指引.md) · [STM32 工程目录](mcu/stm32/) | GPIO、OLED、中断、定时器、ADC、DMA、串口与 I2C/SPI 课程 |
| 把 STM32 外设组合成项目 | [课程综合项目](mcu/stm32/projects/course_capstone/README.md) | 用 `APP` 选择机械臂、网关、小车、记录器等工程入口 |
| 做一个 ESP32 机械臂控制器 | [ESP32 双模控制器](mcu/esp32/esp32_arm_controller/README.md) | Wi-Fi / BLE、舵机命令与 PlatformIO 固件 |
| 做 STM32 / 51 / HPAD / WM8960 综合实验 | [嵌入式实验台](lab/embedded-lab-monorepo/README.md) | 共用驱动、示例工程、主机检查脚本和各自运行说明 |
| 查接线、串口和烧录方法 | [接线与烧录记录](docs/BOARD_WIRING_AND_FLASHING.md) | 板卡接线、端口、下载器和固件操作记录 |
| 检查现有板卡与配件 | [硬件资产总表](docs/HARDWARE_ASSETS.md) · [板卡档案](docs/boards/) | 设备规格、接口、历史实测与当前归属 |
| 给 Linux 小主机做只读体检 | [Hardwire 诊断工具](hardwire/) | 本地/远程只读采集、快照对比与多板卡横评 |

### ① 51 单片机入门与跨工具链最小工程

- `mcu/51/51_mcu/learning/` 将 51 入门课程按课编号整理为 37 个独立目录，从 `lesson_02_01_led_on` 点灯、按键、数码管、矩阵键盘，到定时器、串口、点阵、DS1302、AT24C02、DS18B20、PWM、AD/DA 与红外遥控；原始课件、手册与配套软件保留在 `mcu/51/51单片机入门教程资料/`，方便对照课程来源。
- `mcu/51/at89s52_blink_sdcc/` 是可直接用开源 SDCC 编译的 AT89S52 最小工程：Timer0 毫秒延时驱动 `P1.0` 点灯，`make` 生成 `build/main.hex`，可通过 `FOSC_HZ`、`LED_ACTIVE_LOW`、`LED_PIN` 调整晶振与引脚；同一工程还附带 6 位 74HC595 数码管探针与秒表固件，并给出 USBasp / 51 下载器接线与烧录说明。

### ② STM32 系统外设课程与 `course_capstone` 多形态综合工程

- `mcu/stm32/learning/` 按 `lesson_2-1` 到 `lesson_15-2` 组织课程与板卡配置，覆盖 GPIO、按键与 OLED、外部中断与编码器、定时器 PWM、ADC、DMA、USART 串口、I2C（MPU6050）、SPI（W25Q64）、RTC、低功耗、看门狗与内部 Flash 等外设。
- `mcu/stm32/projects/course_capstone/` 把课程模块组合成可直接切换固件的综合工程，通过 `-DAPP=<name>` 一键选择目标应用，包含机械臂控制 `gesture_arm`、智能家居网关 `smart_home_gateway`、蓝牙遥控小车 `bluetooth_car`、时间戳数据记录器 `data_logger`、平衡球 `balance_ball`、番茄钟 `pomodoro`、一键自检 `self_test`、低功耗前哨站 `low_power_sentry`、电子水平仪 `inclinometer` 等 15 个 APP。默认面向 `stm32f103c8t6`（BluePill），使用 CMake + Arm GNU Toolchain + Ninja 构建，并提供 `flash` 目标。

### ③ ESP32 双模机械臂控制器

- `mcu/esp32/esp32_arm_controller/` 是 PlatformIO 工程，用一块 ESP32 开发板控制 6 路舵机，同时支持 Wi-Fi AP 与 BLE 两种通信方式。
- Wi-Fi 模式创建 `RobotArm_AP` 热点并提供 81 端口 `/ws` WebSocket 服务；BLE 模式提供兼容 Nordic UART Service 的 GATT 服务。指令兼容 `#1P1500T100!` 格式，支持 `STATUS` 查询各舵机位置与 `CENTER` 回中；可用 `pio run`、`pio run --target upload` 和 `pio device monitor` 完成编译、烧录与串口监视。

### ④ 共用嵌入式实验台 `embedded-lab-monorepo`

- `lab/embedded-lab-monorepo/` 把四条学习与迁移主线放在同一工作区：STM32F103 裸机平台（9 个示例与无板主机测试）、STC89C52 / MCS-51（`01_blink`、`03_uart_tx`、`04_key_debounce` 三个 SDCC 示例）、Raspberry Pi HPAD 采集板工具链，以及 WM8960 Audio HAT 驱动与 ALSA 资源。
- `common/`、`boards/`、`cmake/`、`scripts/`、`tests/` 提供共用平台层、板卡配置与构建脚本；在实验台目录运行 `bash scripts/check-all.sh` 会依次检查 STM32、MCS-51 与 HPAD 的主机侧构建、测试和产物。HPAD 工具提供 `hpad monitor`、`hpad log`、`hpad replay`、`hpad status` 子命令，可先用 `mock` 与 `replay` 离线验证采样、记录与回放流程，详见 [HPAD 快速上手](lab/embedded-lab-monorepo/rpi_hpad/QUICKSTART.md)。

### ⑤ `Hardwire` Linux 板卡只读体检与横评 CLI

- `hardwire/` 是无重型依赖的 Python 诊断工具（Python 3.9+），通过 `python3 -m hardwire` 调用，将事实采集与推断分开呈现。
- **只读采集**：`collect --local` 采集本机 CPU、内存、存储、网络与外设拓扑快照；`collect --ssh user@device-host` 通过 SSH 对远程板卡做无侵入采集，可用 `--save snapshot.json` 保存结果。
- **状态比对**：`diff` 比较前后两份快照，定位硬件、内核、网络或外设变化。
- **多板卡横评**：`matrix` 输出常见开发板与小主机的规格、适用场景对比表；`bench` 可运行内存带宽、7-Zip 算力与温升轻量基线并保存 JSON。

## 快速开始

1. **选第一个工程**：点灯从 [AT89S52 点灯工程](mcu/51/at89s52_blink_sdcc/README.md) 开始，STM32 从 [第一课](mcu/stm32/learning/lesson_2-1/) 开始，ESP32 直接看 [双模控制器说明](mcu/esp32/esp32_arm_controller/README.md)。
2. **核对实物与烧录方式**：按目标板对照 [接线与烧录记录](docs/BOARD_WIRING_AND_FLASHING.md)，确认芯片型号、下载器、串口和供电后再上电烧录。
3. **不接开发板先跑本机工具**：

```bash
# 只读采集当前 Linux 主机快照（不修改设备配置）
python3 -m hardwire collect --local

# 对远程板卡只读体检并保存快照
python3 -m hardwire collect --ssh user@device-host --save snapshots/device-host.json

# 对比两份快照与查看多板卡横评
python3 -m hardwire diff snapshots/rock-5c-before.json snapshots/rock-5c-after.json
python3 -m hardwire matrix

# 运行共用实验台的主机侧检查（会生成构建产物）
cd lab/embedded-lab-monorepo
bash scripts/check-all.sh
```

## 接线烧录提示与适用范围

- **上电前核对实物**：板卡供电电压、供电入口、跳线帽、串口和芯片型号以手上的板子与丝印为准；`docs/BOARD_WIRING_AND_FLASHING.md` 中的端口号与工具版本属于对应板卡的历史记录。
- **51 下载器按芯片区分**：STC89C52 走串口 ISP 流程（如 `stcgal`），AT89S52 使用 USBasp / 专用 51 下载器（如 ProgISP 等），两者下载方式与接口不通用；分别参考 [MCS-51 说明](lab/embedded-lab-monorepo/mcs51/README.md) 与 [AT89S52 工程](mcu/51/at89s52_blink_sdcc/README.md)。
- **ESP32 首次烧录与联网**：先通过 USB 烧录 PlatformIO 固件并确认串口日志正常，再让手机或电脑连接设备创建的 `RobotArm_AP` 热点，按模块说明里的设备网关地址、端口 81 与 `/ws` 路径连接；BLE 客户端可扫描 `RobotArm_ESP32`。
- **HPAD 先离线调试**：使用 `hpad monitor --backend mock`、`hpad log` 与 `hpad replay` 完成离线回放与协议核对；真实采集后端支持情况以 [HPAD 快速上手](lab/embedded-lab-monorepo/rpi_hpad/QUICKSTART.md) 为准。
- **Hardwire 全程只读**：探针不修改固件、设备配置、服务或网络设置，也不在目标板上常驻重型依赖；快照与板卡档案用于记录历史体检结果，当前设备状态以 [硬件资产总表](docs/HARDWARE_ASSETS.md) 为准。

## 深入文档与开发验证

- 学习总入口与资料索引：[学习与实验导航](docs/START_HERE.md)、[旧笔记与资料对应关系](docs/legacy/embedded-learning/INDEX.md)
- 硬件资产与板卡记录：[硬件资产与实验平台](docs/HARDWARE_ASSETS.md)、[板卡档案](docs/boards/)、[工具箱历史报告](docs/TOOLCHAIN_SUMMARY.md)、[实战案例](docs/cases/)
- 接线、烧录与工具：[板卡接线与烧录记录](docs/BOARD_WIRING_AND_FLASHING.md)、[嵌入式实验台](lab/embedded-lab-monorepo/README.md)、[Hardwire CLI 源码](hardwire/cli.py)
- 仓库整理过程：[Hardware 与嵌入式学习归集记录](docs/REPOSITORY_CONSOLIDATION.md)

本地测试与检查：

```bash
python3 -m unittest discover -s tests
cd lab/embedded-lab-monorepo
bash scripts/check-all.sh
```

### 维护、贡献与许可

- 新增课程与固件继续归入 `mcu/`，综合实验归入 `lab/`，接线与板卡档案归入 `docs/`，工具脚本归入 `tools/` 或 `hardwire/`；修改后至少运行 `python3 -m unittest discover -s tests`。
- 第三方来源与许可说明保留在对应目录：[嵌入式实验台说明](lab/embedded-lab-monorepo/README.md)、[WM8960 Audio HAT](lab/embedded-lab-monorepo/WM8960-Audio-HAT/README.md) 与各课程目录的 README；板卡档案、快照和历史资料保留各自日期与来源标注。
