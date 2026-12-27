# PROJECT.md

## Why
个人硬件与单片机相关工程、历史采集资料此前散落在多个仓库。本项目将实体硬件代码、微控制器工程（MCU）、固件烧录工具与板卡诊断探针（原 hardwire + embedded-learning）统一收敛至硬件大本营——**`hardware`**，同时保留已售出设备（如树莓派5）的历史快照；当前在手状态以资产总表为准。

## User Intent
1. **纯粹面向实物硬件**：仅涵盖物理硬件与微控制器工程，与云端服务器运维（Ops-Vault）严格物理隔离。
2. **微控制器工程归集**：集中沉淀 51 单片机、STM32、ESP32 机械臂控制器及嵌入式实验台代码。
3. **硬件听诊器与只读体检**：提供快速只读体检诊断，事实与推断严格分离（Evidence-based Diagnostics）。
4. **板卡硬件基准**：建立长期可复现的板卡基线测试（CPU、内存、只读测速、温升），回答物理板卡选型定位。

## Non-goals
- 云端 VPS 舰队与在线生产服务运维（该职责 100% 归属于 `Ops-Vault`）。
- 侵入式客户端：探针绝不在目标开发板上常驻重型依赖。

## Directory Map
- 学习总入口：[学习与实验导航](docs/START_HERE.md)；旧仓库对应关系与逐文件核对结论见[归集记录](docs/REPOSITORY_CONSOLIDATION.md)。`embedded-learning` 已于 2026-11-26 删除，后续新增学习资料与工程统一进入本仓库。
- `mcu/`: 单片机与控制器工程（51, STM32, ESP32）
- `lab/`: 嵌入式综合实验工作区（embedded-lab-monorepo）
- `tools/`: 烧录工具与跨端脚本（flash.ps1, migrate_51.ps1 等）
- `docs/`: 硬件接线、引脚定义、工具链指南与实战调优案例（`docs/cases/`）
- `hardwire/`: 硬件体检探针与只读诊断核心模块（core, targets, benchmarks）
- `snapshots/`: 板卡硬件体检快照数据

## 仓库归集

2026-11-26 再次核对 `embedded-learning` 与本仓库：此前工程已迁入，本次补齐遗漏的旧文档、图示和 Proteus 备份，移除旧文档内的凭据，新增统一学习导航，核对通过后删除旧仓并留存文件与提交历史。历史指令文件改为普通历史说明文件，当前约定仍以根 `AGENTS.md`、本文件和对应目录现行约定为准。保持现有 `master` 分支与工程相对路径，学习资料整理不等于重新验收设备或固件。

本轮任务：[hardware 与 embedded-learning 归集](plans/embedded-consolidation/task_plan.md)，[核对发现](plans/embedded-consolidation/findings.md)，[完成进度](plans/embedded-consolidation/progress.md)。

## 硬件资产与当前规划

- 长期资产入口：[我的硬件资产与实验平台](docs/HARDWARE_ASSETS.md)，逐台记录规格、接口、历史实测、故障、用途、性能比较与下一步；先列全，未知数量与身份保留待核实。
- 选型背景：[淘机与升级限制附录](docs/HARDWARE_SELECTION_CONTEXT.md)，保存新增历史商品和附件来源；在手状态、官方平台规格与实机验收分别记录。
- 当前资产入口以总表为准（2026-11-15回顾更新）：原有i5-3230M、RK3568B2/G16、两台GM800、ROCK 5C Lite、HM170及三台J1900保留；补录HM170的6820HK/32GB与P104-100、AM40、CM-01、Pi2B、K70 Pro、ARM101主从臂、UVC相机、采集板、光模块及车载实物线索。历史持有与当前可用分开；HM65/3230M、RK3399别名等不重复计数。未来购买目标为V15B、Wyse5070、黑豹X2及VICTOR电源；Pi5仍按已售出记录，不根据刷机主机的泛称推定重新购入。
- G16已补独立[设备档案](docs/boards/nsy-g16-plus.md)：完整Armbian、200 GiB根文件与无线SSH；NPU当前不可用。用户估计约80℃，软件读数与现场估计差异未定位，本轮仅记录。
- 国美云实机已核对为GM800 / RK3566，内部Ubuntu与Android双系统沿用安装基线。backup-wifi无线与Tailscale SSH在拔网线重启后通过，固定NPU模型30次输出复验通过；见[设备档案](docs/boards/gm800.md)，大模型与持续负载另验。
- 当前监控规划：[Frigate与HAOS计划](docs/FRIGATE_HAOS_PLAN.md)。保留J1900监控/软路由职责，ROCK已由OTP确认5C Lite / RK3582 / 8GB；官方Radxa OS启动、6核与扩容已验收，MobileNet三核分别推理通过。当前首选home-5ghz无线独立上网与Tailscale SSH通过，backup-wifi保留为备用，旧2.4GHz SSID已停用。矩阵API数值差异、目标YOLO/VPU及对应持续负载仍待验收，见[板卡档案](docs/boards/rock-5c-lite.md)。HAOS宿主从合格且可用的在手x86中再选，已售Pi 5不参与。Frigate部署与准确率尚未现场验收。
- RockDepth首期部署与验收完成（2026-10-12），随后按用户要求暂停：授权网络视频的DA2 Small相对深度服务已验收，当前NPU、回放和RTSP均停止，端口关闭；自启配置保留。非INT8 RKNN转换与AUTO/core0/core1/core2各30帧对照、1800秒NPU连续窗口和300秒故障复验通过，私有Runtime2.3.2与五个CPU Resize算子范围不变。软件唯一[最终报告](https://github.com/qiaoqiao2521/uw-yolo-code-assets/blob/794fed65e19ec9b18154c54f21c718855214fa55/plans/rock5-network-depth/REPORT.md)持有停服前验收；本库维护[板卡当前状态](docs/boards/rock-5c-lite.md#rockdepth-实验部署与验收)及[可重复部署工具](tools/rockdepth/README.md)。VPU/RGA、米制测距、真实监控精度与整板冷启动未验收。
- 本轮进度：[资产整理任务](plans/hardware-asset-records/progress.md)。本轮完成文档整理，不以历史快照证明当前设备状态。
