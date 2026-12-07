# Docs 目录索引

> **Language**: 简体中文 | [English](en/README.md)

本目录存放 `sheng` 平台图形与显示栈的开发指南、架构路线、参数参考、测试报告、源码审计及原生驱动研究方案。

> [!IMPORTANT]
> 向 `UniXNU` 提交 GPU 或显示栈相关 PR 时，未经 Agent 或人类开发者自行测试通过的 PR 一律保持 `Draft`、禁止转为 `Ready for Review`；且必须同步更新本仓库进度并在代码 PR 与 `LLM-Docs` PR 中互链。开工前与提 PR 前请先阅读 [CONTRIBUTING.md](CONTRIBUTING.md)（包含 PR `Draft` 门禁、开发前检索、文件职责、证据分级、负结果记录、脱敏与提交检查清单）。

## `m2v/` — `metal2vulkan` / `AdrenoMetal` / `Turnip` / `Adreno740` / `GopFramebuffer`

- [m2v/GPU_DEVELOPMENT_GUIDE.md](m2v/GPU_DEVELOPMENT_GUIDE.md)：性能分析、8 GiB 内存治理、二次源码审查重点、跨平台构建验证、多仓合并顺序与常见故障定位指南
- [m2v/GPU_ARCHITECTURE_AND_ROADMAP.md](m2v/GPU_ARCHITECTURE_AND_ROADMAP.md)：P0–P3 与阶段二优化路线、门禁方法、C2 `CAMetalLayer` 三帧卡死根因、3 级直扫流水线、`3D-0` / `P0-B1` 与系统 120 Hz 解锁说明
- [m2v/NATIVE_HOTPATH_ROADMAP.md](m2v/NATIVE_HOTPATH_ROADMAP.md)：`m2v` 链路高 ROI 渐进原生化路线（N0–N4）：冷热分离、前端 POD 批量跨 FFI、Pass 融合/GMEM、BO 复用与 Turnip 内置原生 2D 执行器契约
- [m2v/GPU_BOOT_ARGS_REFERENCE.md](m2v/GPU_BOOT_ARGS_REFERENCE.md)：`AdrenoMetal`、`Adreno740`、`GopFramebuffer`、`DarwinBoot` 及内存/D/S/N1–N4 实验开关与回退参数完整参考
- [m2v/M2V_GPU_REPORT_2026-11-29.md](m2v/M2V_GPU_REPORT_2026-11-29.md)：M1–M5.2 GPU 120 Hz 优化、M5–M8 专项修复、Post-`m52` 增量与 7 仓上游合并汇总报告
- [m2v/GPU_SOURCE_AUDIT_2026-11-29.md](m2v/GPU_SOURCE_AUDIT_2026-11-29.md)：7 仓上游合并前源码审计记录与 Chrome 158 TestUFO 稀疏采样像素坐标验证
- [m2v/TODO_TRACKER.md](m2v/TODO_TRACKER.md)：M1–M9、阶段四 N0–N4 渐进原生化、内存回收与待实机验收项跟踪表
- [m2v/UKE_GENSHIN_UPSTREAM_REVIEW.md](m2v/UKE_GENSHIN_UPSTREAM_REVIEW.md)：Uke 原神上游审查——独立正确性修复、复制优化及实验路径的依赖、验证与发布门禁

## `native-metal/` — 原生 `Metal → Adreno 740` 长期研究方案

- [native-metal/README.md](native-metal/README.md)：Adreno 740 实测硬件基线与上限、BusyBox + Rust + C++ PM4 架构分工、7 项工程契约、Milestone 0 / Phase 1–6 路线与 120 Hz 三档验收标准
- [native-metal/TODO_TRACKER.md](native-metal/TODO_TRACKER.md)：`NativeMetal` macOS 27.3 桌面渲染当前进度、`UniXNU/NativeMetal` PR 合并记录、已确认负结果与 Phase 5/6 性能优化 TODO
- [native-metal/SHENG_120FPS_ROADMAP.md](native-metal/SHENG_120FPS_ROADMAP.md)：`sheng` Minecraft 持续 120 FPS 与 ACK/QTI 温控、异构调度、总线/GMEM/提交链融合架构路线与实机验收门槛
- [native-metal/MACOS_METAL_BUNDLE_CONTRACT.md](native-metal/MACOS_METAL_BUNDLE_CONTRACT.md)：macOS 27.3 `arm64e` 原生 Metal Bundle 发现与签名契约、私有 SPI 清单、内核 ABI、无 Vulkan 着色器编译链与 Rust PAC 符号重映射
- [native-metal/M2V_REFERENCE_BASELINE.md](native-metal/M2V_REFERENCE_BASELINE.md)：`m2v` 阶段实测性能、CPU 拆解、内存/BO、应用兼容性与 120 Hz 系统避坑参考基线（NativeGPU 推进对照用）
- [native-metal/NATIVE_METAL_BRINGUP_REPORT_2026-11-30.md](native-metal/NATIVE_METAL_BRINGUP_REPORT_2026-11-30.md)：`NativeAdrenoMetalV2` `bot-debug` 点亮与 `nm01–nm04a` 120 Hz 优化报告、代码审查闭环及本地 CDC 视频录制工具用法

## `reports/` — 实机验收与整合清单

- [reports/SHENG_MC120_OPTIMIZATION_REPORT.md](reports/SHENG_MC120_OPTIMIZATION_REPORT.md)：`sheng` Minecraft 100–120 FPS 全栈优化与 R1–R12 实机验证报告（含 R16→R12 静态/3K/真实 `5.6 m/s` 动态演进、4 仓本地已验证提交 SHA、ACK 机制总结、新增回退开关与安全红线验证）
- [reports/TestTodo.md](reports/TestTodo.md)：`sheng` 8 GiB NativeGPU R1–R16 实机测试与优化总验收清单（启动内存回收、系统内存压降、ShaderCache 门禁、120 Hz/Chrome 液态玻璃与 Minecraft）
- [reports/2PRs_TodoList.md](reports/2PRs_TodoList.md)：28 PR 本地整合验收与上游合并逐组核对清单（基线 2026-12-02）
