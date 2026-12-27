# Hardware · 51 / STM32 / ESP32 嵌入式实战与硬件实验库

面向嵌入式学习者和硬件创客的实战仓库：拿起一块板子，就能找到 51/AT89S52 入门工程、STM32 课程模板与综合实验、ESP32 机械臂控制器、嵌入式实验台，以及对应的接线、烧录和本地硬件体检工具。

## 按目标开始

| 你想做什么 | 从这里打开 | 你能拿到什么 |
| --- | --- | --- |
| 先学 51 单片机 | [51 工程目录](mcu/51/) · [整理课程](mcu/51/51_mcu/README.md) | 按课整理的 Keil C51 源码，以及原课程资料包 |
| 用 AT89S52 做最小点灯实验 | [AT89S52 + SDCC 工程](mcu/51/at89s52_blink_sdcc/README.md) | 独立最小工程、LED/数码管示例和烧录说明 |
| 系统学 STM32 | [STM32 学习指引](mcu/stm32/learning/学习指引.md) · [STM32 工程目录](mcu/stm32/) | GPIO、OLED、中断、定时器、ADC、DMA、串口与 I2C/SPI 课程 |
| 把 STM32 外设组合成项目 | [课程综合项目](mcu/stm32/projects/course_capstone/README.md) | 用 `APP` 选择机械臂、网关、小车、记录器等工程入口 |
| 做一个 ESP32 机械臂控制器 | [ESP32 双模控制器](mcu/esp32/esp32_arm_controller/README.md) | Wi-Fi / BLE、舵机命令与 PlatformIO 固件 |
| 做 STM32 / 51 / HPAD / WM8960 综合实验 | [嵌入式实验台](lab/embedded-lab-monorepo/README.md) | 共用驱动、示例工程、主机检查脚本和各自验证边界 |
| 查接线、串口和烧录方法 | [接线与烧录记录](docs/BOARD_WIRING_AND_FLASHING.md) | 板卡接线、端口、下载器和固件操作记录 |
| 检查现有板卡与配件 | [硬件资产总表](docs/HARDWARE_ASSETS.md) · [板卡档案](docs/boards/) | 设备规格、接口、历史实测与当前归属 |
| 给 Linux 小主机做只读体检 | [Hardwire 诊断工具](#hardwire-诊断工具) | 本地/远程只读采集、快照对比与多板卡横评 |

## 快速开始（三步）

1. 先选第一块板：点灯从 [AT89S52 点灯工程](mcu/51/at89s52_blink_sdcc/README.md)，STM32 从 [第一课](mcu/stm32/learning/lesson_2-1/) 开始，ESP32 直接看 [双模控制器说明](mcu/esp32/esp32_arm_controller/README.md)。
2. 按目标板核对[接线与烧录记录](docs/BOARD_WIRING_AND_FLASHING.md)，确认芯片型号、下载器和串口后再烧录。
3. 不接板也能先检查本机诊断工具：`python3 -m hardwire collect --local`。

综合实验台的软件检查从仓库根目录运行（会生成构建产物，不代表真板验收）：

```bash
cd lab/embedded-lab-monorepo
bash scripts/check-all.sh
```

## 仓库里有什么

| 目录 | 内容 |
| --- | --- |
| `mcu/51/` | 51 单片机整理课程、AT89S52/SDCC 最小工程和原课程资料 |
| `mcu/stm32/` | 按章节组织的 STM32 学习工程、模板和课程综合项目 |
| `mcu/esp32/` | ESP32 机械臂双模控制器与外设固件 |
| `lab/embedded-lab-monorepo/` | STM32F103、STC89C52、HPAD 和 WM8960 共用实验台 |
| `hardwire/` | 只读硬件探针、状态快照与板卡对比诊断 |
| `tools/` | 烧录脚本、跨端同步与 RockDepth 板端部署工具 |
| `docs/` | 学习导航、资产总表、接线烧录、板卡档案、案例和旧资料索引 |
| `snapshots/` | 历史硬件体检快照 |
| `tests/` | 诊断工具的自动检查 |

## 烧录、接线与真实板卡边界

- 先核对实物：板卡型号、供电、串口、下载器和跳线帽要以手上的板子为准，不要直接套用历史记录里的串口号或工具版本。
- 编译通过不等于真板通过：本仓库的离线构建和测试不连接开发板，烧录成功也不等于外设功能已经验收。
- 51 不同目标芯片的下载方式不同：STC89C52、AT89S52 分别看 [实验台 51 说明](lab/embedded-lab-monorepo/mcs51/README.md) 和 [AT89S52 工程](mcu/51/at89s52_blink_sdcc/README.md)。
- ESP32 机械臂默认使用 AP 热点模式（`192.168.4.1`）时先确认固件已烧录，再连接设备热点。
- 硬件体检只做只读采集，不修改固件、不接管设备；HPAD 的 `real` 后端尚未接入真实板卡，先按 [HPAD 快速上手](lab/embedded-lab-monorepo/rpi_hpad/QUICKSTART.md) 使用 `mock / replay`。
- [板卡档案](docs/boards/) 与 `snapshots/` 是历史记录，设备当前状态以[硬件资产总表](docs/HARDWARE_ASSETS.md)为准。

## Hardwire 诊断工具

```bash
python3 -m hardwire collect --local
python3 -m hardwire collect --ssh user@device-host
python3 -m hardwire diff snapshots/rock-5c-before.json snapshots/rock-5c-after.json
python3 -m hardwire matrix
```

## 资料与维护

- 全部学习路线与选实验入口：[学习与实验导航](docs/START_HERE.md)
- 设备、配件和用途：[硬件资产与实验平台](docs/HARDWARE_ASSETS.md)
- 板卡接线与烧录：[接线与烧录记录](docs/BOARD_WIRING_AND_FLASHING.md)
- 旧笔记、接线图和资料对应关系：[旧资料索引](docs/legacy/embedded-learning/INDEX.md)
- 历史仓库归集记录：[docs/REPOSITORY_CONSOLIDATION.md](docs/REPOSITORY_CONSOLIDATION.md)
