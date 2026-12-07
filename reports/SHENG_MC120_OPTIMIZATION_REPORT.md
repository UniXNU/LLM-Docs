# `sheng` Minecraft 100–120 FPS 全栈优化与 R1–R12 实机验证报告

> **Language**: 简体中文 | [English](../en/reports/SHENG_MC120_OPTIMIZATION_REPORT.md)

- **进度状态**：待合并（本地实机已验证）
- **验证结果**：构建：通过；单测：通过（主机 ASan/UBSan + `Adreno740` 8/8 单测 + `NativeMetal` Rust 单测 + `porting-record.py check`）；实机：通过（R1–R12 完整实机回归，全部通过 RAM `fastboot boot` 与只读 TWRP 日志回收验证，严禁刷写 UFS）
- **证据类型**：跨仓源码审查 + 构建/单测 + R1–R12 完整实机回归与同机 A/B 对照
- **适用平台**：Xiaomi Pad 6S Pro（`sheng`，SM8550-AB：`cpu0–2` `3×A510` 共享 `VDD_APC0`，`cpu3–4` `2×A715` + `cpu5–6` `2×A710` + `cpu7` `1×Cortex-X3` 共享 `VDD_APC1`，Adreno 740 `0x43050a01`，8 GiB LPDDR5X，`3048×2032 @ 120 Hz`），macOS 27.3 `26C5035r` / XNU 12377
- **基准场景**：Minecraft `1.21.4-fabric-perf`（Fabric + Sodium 0.6.13 + Lithium，固定 `ShengBenchWorld` 稠密森林，`renderDistance=8`，`enableVsync=false`，干净桌面：关闭台前调度与活动监视器）：
  - 静态 `1524×1016` Retina（逻辑 `762×508`，冷启与热稳态）；
  - 静态原生 3K `3048×2032`（逻辑 `1524×1016`）；
  - 真实渲染稠密森林 `5.6 m/s` 动态奔跑扫视（`0.28 blocks/tick = 5.60 m/s` 匹配原版奔跑速度，`±25°` 偏航扫视，`Y=92`，`pitch=0`，每轮穿越约 `330–351` 格 / `20.4–21.9` 个区块，前后双张画面均经目视核验为 100% 完整渲染森林、零未加载虚空）。
- **关联文档**：优化路线提案见 [SHENG_120FPS_ROADMAP.md](../native-metal/SHENG_120FPS_ROADMAP.md)，R1–R16 历史基线见 [TestTodo.md](TestTodo.md)，现行启动参数见 [GPU_BOOT_ARGS_REFERENCE.md](../m2v/GPU_BOOT_ARGS_REFERENCE.md)。

---

## 1. 最终本地验证提交汇总（4 仓，待合入上游）

以下 4 仓改动均基于最新上游 `main`（并本地合入 `UniXNU/UniXNU-sheng` PR #171 与 `UniXNU/NativeMetal` PR #69）构建并完成 R12 最终候选镜像实机闭环，工作区均干净且尚未推送至远端：

| 仓库 | 最终本地提交 SHA（完整 40 位） | 状态 | 核心改动范围 |
| --- | --- | --- | --- |
| `UniXNU/UniXNU-sheng` | `98278fe09f5ed0dcd43d87d0dbd2295a09fe95d9` | 本地实机已验证 / 待合入上游 | ACK/主线对齐分域温控与 `ThermalPolicy.h`、保留 PR #171 多源 `ThermalLevel`、`CpuFreqProbe.cpp` Method 21 计数与效率拐点 `d0`/`d1` 治理、`GpuPowerProbe.cpp` 去硬锁与温控上限、`sheng-edge-prime-cpu.patch` Prime X3 独占保留与 CLPC WFI `0xBFu` 停核默认策略、ASan/UBSan 主机测试 |
| `UniXNU/NativeMetal` | `1d87a67c4b7fa12ec9bb98e7e7754e583a7fa936` | 本地实机已验证 / 待合入上游 | 非合成器客户端 IOSurface WB-IS 一致性导入、WC 非缓存导入探测跳过 `dc cvac`、OpenGL 队列内联提交、每队列 OQ scratch 空闲表、64 槽 `ro_cache` 与 16 槽 `domain_cache`、选择性描述符清零与延迟 CB 集合初始化 |
| `UniXNU/Adreno740` | `a7bcaaaeb4b3b303305f04f02392b447d12acd0e` | 本地实机已验证 / 待合入上游 | 导出 `native_adreno_submit_count()` 与 GPU 渲染线程调度钩子、默认 `gpu-impw-seed-skip=2`、Ring 1 `1.2 ms` 最小时间片防抢占乒乓、可选 WB-IS 客户端导入与 `RequireUncached` 探测、无锁两阶段 `WorkComplete` 退休与跨 VM 别名安全屏障 |
| `UniXNU/UniXNU` | `7d34bf1f109df9811a1a2bbe498d731b01f2f966` | 本地实机已验证 / 待合入上游 | 组件清单锁定上述 `UniXNU/Adreno740` 提交 |

---

## 2. R16 基线 → R1–R12 实机性能演进表

所有帧率均为显示端 `GopFramebuffer` `[mfb c2]` 实际确认翻页帧率（与 `WindowServer` 提交率交叉一致）；全部静态与 R9–R12 动态截图均经目视核验无花屏、无伪影、无未加载虚空。

| 轮次 | 核心机制变化 | 静态 `1524` 冷启（FPS avg / peak） | 静态 `1524` 热稳（FPS avg / peak） | 静态 3K `3048×2032`（FPS avg / peak） | 动态 `5.6 m/s` 森林（FPS 32s avg / 稳态 / peak） | 关键观测与结论 |
| --- | --- | --- | --- | --- | --- | --- |
| **R16 基线** | 上游基线（`over_any` 75%/50% 全局温控崖、`displayBound→680 MHz`、无 Method 21 计数） | `79–83`（`qos`/`qos2`） | `79–83` | `50–51` / `54.5`（R15 森林） | 未测 | `d1/d2` 被压 50% 而 `d0` 满频 2016 MHz；`publish` 达 `172.4 µs/sub`，16k+ 抢占切换 |
| **R1** | ACK 分域温控 + E-first 退频 + 去 GPU 硬锁 + Method 21 计数 + `impw-seed-skip=2` + Ring 1 `1.2 ms` 切片 | `74.5`（后段 `79.5 / 81.0`） | 未单测 | `58.2–59.5`（天际视角） | 未测 | `publish` 降约 72× 至 `2.4 µs/sub`、稳态 0 抢占；但 CPU 7 仍丢失 Render 线程（busy 跌至 39–59%） |
| **R2** | `d2` 100% 帧地板 + OQ scratch 复用 + `commitAndWaitUntilSubmitted` 优化 | `71.5–77.0 / 79.5` | 未单测 | `45.0–48.1`（森林） | 未测 | `pool_h=0`、Wired 降 134 MiB；但 `sched_edge` 空闲窃取仍把 Render 拉散到 Gold（CPU 7 仅 40–52%） |
| **R3** | XNU CPU 7 `bound_runq` 绑定与防窃取 + GL 内联提交 | `86.8 / 92.5` | 未单测 | `51.0 / 52.5` | 未测 | CPU 7 驻留升至中位 `978‰`、0 提交队列等待，+13–15 FPS；暴露 `d2` 热态 LMh 压频 |
| **R4** | `NativeMetal` 非 RT 完成执行器与批量脏 BO + 尝试 `d1` 软件退频 `2054 MHz` | 未单测（同机热启） | `83.8 / 87.5` | `47.4 / 51.5` | 未测 | **关键硬件负结果**：共享 `VDD_APC1` 使 `d1` 软件退票在 `d2=2956` 时被抬回 `2592 MHz`；`[submit]` 降至 `12.86 µs` |
| **R5** | 非合成器 IOSurface WB-IS 一致性（Fix A）+ 无锁退休（Fix B）+ UT/BG 留驻 A510 | `82.36 / 90.5` | `88.38 / 92.0` | `54.71 / 56.5` | 未测 | **`[maint] complete` 从 `10.5–12.9 GiB` 彻底清零至 `0 KiB`**；`100%` GPU 作业 `< 8 ms` |
| **R6** | `REQUIRE_UNCACHED` WC 探测免 `dc cvac` + `PrepareScratch` 池化 + `d1` LMh 限频 `2188–2323 MHz` | `93.80 / 95.5`（稳态） | `94.00 / 107.0`（稳态，曾破百） | `56.06 / 58.0` | 未测 | `NativeMetal` CPU 占比腰斩（`21.4% → 9.4%`）；首破 100 FPS 峰值（`107.0`） |
| **R7** | 阻断多核 Gold 虚假 `3.19 GHz` 升压 + 64 槽 `ro_cache` / 16 槽 `domain_cache` + 选择性清零 | `86.75 / 92.5`（含后台活动监视器） | `91.94 / 94.0`（零抖动，min `90.0`） | `54.17 / 58.5` | 未测 | 干净桌面全窗零抖动；但 3–4 个 Gold 满载仍令 `d2` 均值被 LMh 压至 `~2686 MHz`（差约 1 ms/帧） |
| **R8** | 首次引入原生 XNU CLPC WFI 停核（停双 A710 `0x9Fu`）+ `edge-gold-spill-e=1` | `73.19 / 77.5` | `90.50 / 93.0` | `48.27 / 55.0` | 未测 | **负结果定位**：`d2` 100% 锁满 `2956.8 MHz`（最凉 `31.3 °C`），但 `WindowServer` 抢占 CPU 7 且 2×Gold 饥饿拖垮帧率 |
| **R9** | `sheng_prime_reserved_for_render` 隔离 `WindowServer` 至 A715 + 改停单核 A710（`0xBFu`） | `93.10` / 稳态 **`101.50`** / `102.5` | `97.43` / 稳态 **`99.92`**（复测 **`101.66 / 105.30 / 113.0`**） | `57.08` / 稳态 **`59.83`** / `61.5` | 跑 B `71.9 / 90.5`；跑 C **`89.03 / 94.21 (14s) / 98.5`** | **静态突破 100–113 FPS**；建立真实 `5.6 m/s` 动态基准（淘汰失真的 `0.85 b/t` 虚空测试），定位动态瓶颈为 3 核 Gold 满载拖低 `d2` 至 `2491–2580 MHz` |
| **R10** | 自适应 `0xBFu→0x9Fu` + 解除 `d0` 限频放至 `2016 MHz` | `86.94 / 94.0` | `88.90 / 93.5` | **`60.10 / 60.5`**（锁 60） | 跑 1 `84.85 / 88.0 / 97.0`；跑 2 `83.41 / 84.77 / 91.5` | **负结果定位**：`d0=2016 MHz` 耗尽 SM8550 整包功耗预算，直接夺走 `d2` `365–614 MHz` 并误触发静态 `0x9Fu` |
| **R11** | `d0` 效率拐点封顶（`1344 / 1017.6 / 902.4 MHz`）+ `0xBFu` 主态 + `d1` 限频修剪 `2054.4 MHz` + 保守后备 `0x9Fu` | `98.00 / 102.5` | **`101.40 / 104.5`**（0 次误 `0x9f`） | `59.10 / 61.5` | 跑 1（`0xbf`）：**`96.41 / 102.69 (16s) / 112.0`**；跑 2（`0x9f`）：`85.36 / 92.0` | **同机决定性 A/B**：`0xbf` 首破 100–112 FPS 动态门槛，而同条件下 `0x9f` 即使 `d2` 高 20 MHz 仍低 `11–17 FPS` |
| **R12（最终候选）** | 默认 `edge-gold-lmh-shed=1` 切为固定 Stage-1 `0xBFu`（3 Gold + 1 Prime，`=3` 保留为可选自适应） | `96.60 / 101.5` | `98.00`（前）/ `97.42`（后），峰 **`102.5`** | **`59.80 / 61.5`**（`0 >16ms`） | 跑 1：**`96.19 / 101.62 (16s) / 115.5`**；跑 2：**`95.72 / 102.81 (16s) / 112.0`** | **全项达标**：5 场景 64/64 有效样本 100% 保持 `0xbf`（0 次 `0x9f`），双动态轮稳态均破百且峰值 `112–115.5 FPS`，`41,676` 作业 `0 >8ms`，`0 KiB` 维护 |

---

## 3. 核心机制总结（ACK / Linux 主线对齐 + XNU/GPU 协同）

1. **SM8550-AB 双供电轨与共享整包功耗约束治理（`UniXNU-sheng/package/{ThermalPolicy.h,CpuFreqProbe.cpp}`）**：
   - 拆除原 `over_any` 触发全 CPU 75%/50% 阶梯悬崖，在保留 PR #171 `ThermalLevel`（`108 °C` SoC / `52 °C` 电池 3 秒 `SLEEPING` 及 `IOPMrootDomain` 门控）的前提下，采用 ACK 对齐的渐进曲线（`d1` 98–106 °C、`d2` 100–107 °C 线性退频，DDR `mem-thermal` 90/85 °C 迟滞并按失效闭环保留最后有效热快照）。
   - 实机同机 A/B 证实：虽然 `d0`（3×A510）位于 `VDD_APC0`、`d1+d2` 共享 `VDD_APC1`，但 SM8550 固件 LMh 施加整包总功耗预算。`d0` 冲至 `1785–2016 MHz` V²f 陡峭区会直接拉低 `d2` `365–614 MHz`。R11/R12 在活跃渲染帧期或停核激活且 `d2_busy_pm >= 500` 时通过 `sheng_d0_framing_cap_khz()` 将 `d0` 限制在效率拐点（常态 `≤ 1344 MHz`，`d2` 受限或 P-LMh 时 `≤ 1017.6 MHz`，严重受限 `< 92%` 时 `≤ 902.4 MHz`，严格不低于 `gEFloorKHz=768 MHz` 且遵循稀疏 LUT 下界守卫）。
   - 阻断多核 Gold 活跃时 `d2` 的虚假 `3187.2 MHz` 升压请求（防止共享 `VDD_APC1` 抬升电压反触发固件 LMh），同时在 `d2` 限频且停核激活时将 `d1` 再微修 1 档至 `2054.4 MHz`。
   - 通过 `native_adreno_submit_count()` 修复 Method 21（`SubmitNative`）帧活动检测，同时豁免 `d0` 免受 60% 帧地板拉高。
2. **原生 XNU CLPC WFI 停核与 `3+4+1` 异构调度隔离（`sheng-edge-prime-cpu.patch` + `CpuFreqProbe.cpp`）**：
   - 在 `sheng-edge-prime-cpu.patch` 全部 5 处 XNU 选核/抢占/防窃取路径引入 8 槽无锁 seqlock GPU 渲染租约（250 ms）与 `sheng_prime_reserved_for_render` 机制：将 `role >= 3`（Minecraft Render）稳定绑定在 Prime X3（CPU 7），同时把 `WindowServer`（`role == 2, pri 79`）无饥饿地引导至 `A715`（`cpu3–4`）并行合成，避免其以 ~92 次/秒抢占 CPU 7。
   - 利用 XNU 原生 `sched_perfcontrol_update_recommended_cores()`（在 `armcpu_cpu_init_completed != 0` 且释放 `gLock` 后调用，仅通过 WFI 降推荐、从不下电核心），默认在渲染期间采用 **固定 Stage-1 `0xBFu`**（仅停 `cpu6`，保留 `2×A715 + 1×A710 + 1×X3`），在释放 `VDD_APC1` 功耗/热预算的同时彻底避免 `0x9Fu`（2×Gold）导致的区块网格构建与同步等待饥饿。
   - 活跃渲染期间将 `UT`/`BG` 后台任务保留在 A510，并允许 `role == 0` 溢出队列向 E 核泄洪（`edge-gold-spill-e=1`）。
3. **GPU DCVS、抢占与 `NativeMetal` / `Adreno740` 缓存零冗余路径**：
   - `GpuPowerProbe.cpp` 移除 `displayBound` 无条件锁 `680 MHz` 与固定 `550 MHz` 地板（默认活动下限降至 3 档），并在 floor/touch/wake 之后严格单调叠加 ACK 风格 GPU 温控上限（88/92/96 °C 2 °C 迟滞 + PR #171 `TRAPPING`/`SLEEPING`）。
   - `Adreno740` + `NativeMetal` 对非合成器客户端外部 IOSurface 启用可选 WB-IS RW 一致性导入（**严格排除 `WindowServer`/`backboardd` 扫描输出与 `ownerUncached` 表面**），同时通过 `RequireUncached` 探测确认 `ownerUncached` WC 非缓存导入（含合成器表面）以跳过冗余 CPU `dc cvac`，并配合两阶段无锁完成退休，将每轮 `10.5–12.9 GiB` 的 `dc civac` 维护风暴降至 **`0 KiB`**；叠加 OpenGL 队列内联提交、OQ scratch 空闲表、64 槽 `ro_cache` / 16 槽 `domain_cache`、选择性描述符清零与 Ring 1 `1.2 ms` 最小时间片，使 `NativeMetal` CPU 占用减半、内核提交耗时降至 `~11.5–12.1 µs/sub`，稳态 GPU 作业 `100% < 8 ms`。

---

## 4. 新增启动参数与环境变量回退清单

以下全部新增开关均为 **`[本地实机已验证 / 待合入上游]`**，均可回退至基线行为：内核 boot-args 在下次引导生效，用户态环境变量在进程初始化时读取并缓存：

### 4.1 内核 Boot-Args（`UniXNU-sheng` 与 `Adreno740`）

| 参数名 | 状态 | 默认值 | 回退值 | 仓库与落点 | 作用说明 |
| --- | --- | --- | --- | --- | --- |
| `cpufreq-thermal-legacy` | `[本地实机已验证 / 待合入上游]` | `0` | `1` | `UniXNU-sheng` (`package/CpuFreqProbe.cpp`) | 恢复旧版 `over_any` 75%/50% CPU 温控策略并禁用新分域/停核策略 |
| `cpufreq-e-shed` | `[本地实机已验证 / 待合入上游]` | `1` | `0` | `UniXNU-sheng` (`package/CpuFreqProbe.cpp`) | 启用 E 核优先退频与帧期效率拐点 `d0` 上限（`1344/1017.6/902.4 MHz`） |
| `cpufreq-prime-frame-pct` | `[本地实机已验证 / 待合入上游]` | `100` | `60` | `UniXNU-sheng` (`package/CpuFreqProbe.cpp`) | 渲染帧期内 Prime X3（`d2`）非 Turbo 帧地板百分比 |
| `cpufreq-d1-lmh-cap` | `[本地实机已验证 / 待合入上游]` | `2323`（MHz） | `0` | `UniXNU-sheng` (`package/CpuFreqProbe.cpp`) | 活跃渲染期间多核 Gold 负载/LMh 协同上限（`2323/2188.8/2054.4 MHz`） |
| `edge-gold-lmh-shed` | `[本地实机已验证 / 待合入上游]` | `1` | `0` | `UniXNU-sheng` (`package/CpuFreqProbe.cpp`, `ThermalPolicy.h`) | CLPC WFI 停核模式：`1`=固定 Stage-1 `0xBFu`（默认），`2`=强制 `0x9Fu`，`3`=自适应 `0xBFu↔0x9Fu`，`0`=禁用（`0xFFu`） |
| `cpufreq-d2-shed-turbo` | `[本地实机已验证 / 待合入上游]` | `0` | `0` | `UniXNU-sheng` (`package/CpuFreqProbe.cpp`) | 可选开启停核且无 LMh 限频时的 `d2` `3187.2 MHz` Turbo 尝试（默认关闭） |
| `gpu-dcvs-display-top` | `[本地实机已验证 / 待合入上游]` | `0` | `1` | `UniXNU-sheng` (`package/GpuPowerProbe.cpp`) | `1` 恢复旧版 `displayBound` 无条件顶票 `680 MHz` |
| `gpu-dcvs-active-min` | `[本地实机已验证 / 待合入上游]` | `3` | `6` | `UniXNU-sheng` (`package/GpuPowerProbe.cpp`) | 活跃期 GPU DCVS 最低 LUT 档位（旧版硬编码 `6`） |
| `gpu-dcvs-thermal` | `[本地实机已验证 / 待合入上游]` | `1` | `0` | `UniXNU-sheng` (`package/GpuPowerProbe.cpp`) | 启用 ACK 风格 GPU 温控上限（88/92/96 °C 2 °C 迟滞 + PR #171 压力联动） |
| `gpu-dcvs-span` | `[本地实机已验证 / 待合入上游]` | `3` | `1` | `UniXNU-sheng` (`package/GpuPowerProbe.cpp`) | GPU DCVS 平滑降档观察窗口长度（上游 `origin/main` 默认 `1`） |
| `edge-prime-cpu` | `[本地实机已验证 / 待合入上游]` | `7` | `-1` | `UniXNU-sheng` (`patches/xnu-12377/sheng-edge-prime-cpu.patch`) | Prime 核编号（默认启用 CPU 7 渲染租约与 `WindowServer` 隔离；`-1` 关闭） |
| `edge-gpu-render-boost` | `[本地实机已验证 / 待合入上游]` | `1` | `0` | `UniXNU-sheng` (`patches/xnu-12377/sheng-edge-prime-cpu.patch`) | 启用活跃 GPU 渲染线程 `TH_BUCKET_SHARE_FG` 交互性下限与 Prime 独占保护 |
| `edge-ep-bg-keep` | `[本地实机已验证 / 待合入上游]` | `1` | `0` | `UniXNU-sheng` (`patches/xnu-12377/sheng-edge-prime-cpu.patch`) | 渲染期将 `UT`/`BG` 后台线程保留在 E 核（A510），减少对 `VDD_APC1` 的扰动 |
| `edge-gold-spill-e` | `[本地实机已验证 / 待合入上游]` | `1` | `0` | `UniXNU-sheng` (`patches/xnu-12377/sheng-edge-prime-cpu.patch`) | WFI 停核激活且 Gold 过载时允许普通 `role==0` 任务向 A510 溢流 |
| `gpu-impw-seed-skip` | `[本地实机已验证 / 待合入上游]` | `2` | `0` / `1` | `UniXNU/Adreno740` (`NativeAdrenoVm.cpp`) | 默认 `2` 对 RO+RW 跳过冗余提交前 `dc cvac`（保留 `WorkComplete` `dc civac`） |
| `gpu-preempt-min-slice-us` | `[本地实机已验证 / 待合入上游]` | `1200` | `0` | `UniXNU/Adreno740` (`NativeAdrenoSubmit.cpp`) | Ring 1 最小执行时间片（µs，上限 4000；仅当 Ring 0 空闲时生效，`0` 下次引导回退基线） |
| `gpu-import-rw-coherent` | `[本地实机已验证 / 待合入上游]` | `1` | `0` | `UniXNU/Adreno740` (`NativeAdrenoUserClient.cpp`) | 允许非合成器客户端按标志请求 WB-IS 一致性导入 |

### 4.2 用户态环境变量（`UniXNU/NativeMetal`）

| 环境变量 | 状态 | 默认行为 | 回退值 | 落点 | 作用说明 |
| --- | --- | --- | --- | --- | --- |
| `NM_V2_COHERENT_CLIENT_IOSURFACE` | `[本地实机已验证 / 待合入上游]` | 开启（非 `0`/`false`/`off`） | `0` | `rust/backend-xnu-adreno` | 非合成器客户端外部 IOSurface 请求 WB-IS RW 一致性导入 |
| `NM_V2_SKIP_WC_IMPORT_MAINT` | `[本地实机已验证 / 待合入上游]` | 开启（非 `0`/`false`/`off`） | `0` | `rust/backend-xnu-adreno` | 探测经内核确认的 WC 非缓存导入并跳过冗余 CPU `dc cvac` |
| `NM_V2_GL_ASYNC_COMMIT` | `[本地实机已验证 / 待合入上游]` | 关闭（默认内联提交） | `1` | `objc/NativeAdrenoMetalV2/NativeAdrenoMetalV2.mm` | `1` 恢复 OpenGL 客户端队列异步提交至后台线程 |
| `NM_V2_GCD_COMPLETION` | `[本地实机已验证 / 待合入上游]` | 关闭（默认非 RT 专用执行器） | `1` | `objc/NativeAdrenoMetalV2/NativeAdrenoMetalV2.mm` | `1` 恢复通过 GCD 派发命令缓冲完成回调 |
| `NM_V2_ZERO_FULL_DESC_SLICE` | `[本地实机已验证 / 待合入上游]` | 关闭（默认选择性清零） | `1` | `objc/NativeAdrenoMetalV2/NativeAdrenoMetalV2.mm` | `1` 恢复每次整段清零描述符切片 |

---

## 5. 安全边界与自动化验证清单

1. **硬件与内核安全红线（全部保持原样、零削弱）**：
   - Seatbelt 策略、TSENS 硬 trip、PMIC/电池保护、固件 LMh、PR #171 `ThermalLevel.{h,cpp}`（`108 °C` SoC / `52 °C` 电池 3 秒 `SLEEPING` 触发与 `IOPMrootDomain` 门控）全部原封不动；`pressure_level >= 3`（`TRAPPING`/`SLEEPING`）立即撤销停核恢复 `0xFFu` 并将 CPU/GPU 强制压至安全档位。
   - `gEFloorKHz >= 768 MHz` 与 DDR 热保护 `<= 66%` 护栏经单调后置检查与稀疏 LUT 边界守卫强制执行。
   - 共享 TCS 2 继续采用 `AppsSmmuLock` + 轮询完成机制，**未开启 `RSC_DRV_IRQ_ENABLE` bit 2**。
   - `WindowServer`/`backboardd` 扫描输出与 `ownerUncached` 表面维持非一致性映射；跨 VM 导入对象在无锁完成维护期间施加提交隔离屏障。
   - 全程仅通过 RAM `fastboot boot` 与只读 TWRP 日志采集验证，未触碰或刷写 UFS。
2. **主机单测与实机长跑健康度**：
   - 主机 ASan/UBSan 全部通过：`check-thermal-level-host.py`、`check-thermal-policy-host.py`（含 20k 并发 seqlock 压测）、`check-cpufreq-snapshot-host.py`（全部 14 场景，含 `e-headroom-policy: 169` 与 `gold-shed-policy: 144` 项校验）、`porting-record.py check`（18 项）、`Adreno740` 8/8 单测与 `NativeMetal` Rust 单测。
   - R12 最终候选全周期（566 s 连续运行 5 个重负载基准场景）：`0` panic、`0` SError、`0` OODMEM、`0` `gpu_seatbelt_deny`、`0` `ThermalTrap`、`0` `kIOPMOverTemp`、`0` `watchdog`、`0` `guilty`、5 个稳态 MC 运行窗口内 `0` GPU hang 与 `0` 显示回退（`fb`）、`swap = 0.0 MiB`、电池温度稳定 `33.3 °C`。
