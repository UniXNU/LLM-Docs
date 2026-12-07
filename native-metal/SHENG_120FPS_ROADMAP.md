# `sheng` Minecraft 持续 120 FPS 与 ACK 机制融合路线

> **Language**: 简体中文 | [English](../en/native-metal/SHENG_120FPS_ROADMAP.md)

- **进度状态**：待处理（架构设计提案）
- **验证结果**：构建：未验证；单测：未验证；实机：未验证
- **证据类型**：R15/R16 实机基线 + 跨仓源码审查 + 融合架构设计（设计提案与实测结论分开记录）
- **适用基线**：Xiaomi Pad 6S Pro（`sheng`，SM8550-AB：`3×A510` + `4×A715/A710` + `1×Cortex-X3`，Adreno 740 `0x43050a01`，8 GiB LPDDR5X，`3048×2032 @ 120 Hz`），macOS 27.3 `26C5035r` / XNU 12377
  - **R16 实测基线**：完整镜像与运行记录见 [TestTodo.md](../reports/TestTodo.md)（`UniXNU/NativeMetal` `b264bf8ccf73ffe14d78b48840560445136d9624`、`UniXNU/UniXNU` `816e8d19003b18ecbe725540bd62783030330f19`、`UniXNU/UniXNU-sheng` `d5dc6ea1fd1ad4371317ecbd437c55bccba58e7d`，以及 R16 本地集成 `Adreno740`）
  - **本文源码审查基线（上游 `main`）**：
    - `UniXNU/NativeMetal`：`f884d7ea60213e366d6b3da4d3427ac151b41ad2`
    - `UniXNU/UniXNU-sheng`：`1dea4c6533b7d178e31292dac2dd1970ceebf487`
    - `UniXNU/UniXNU`：`f383c9fad229bee0e9b2161fd05c6eaf78bc858e`
    - `UniXNU/Adreno740`：`a8a41de8c65c903887083ad7e02ef2b69ab8cbde`
- **开关与回退原则**：下文全部新开关均为 **`[待合入]`**，提议默认 `0`；移除参数或设为 `0` 立即回到现行基线策略。用户态/JVM 策略通过对应客户端启动配置传入，不建议全局生效。现行启动参数见 [GPU_BOOT_ARGS_REFERENCE.md](../m2v/GPU_BOOT_ARGS_REFERENCE.md)，R1–R16 实测详情见 [TestTodo.md](../reports/TestTodo.md)。
- **后续落地实机验证**：基于本路线中 ACK/主线对齐温控、异构调度、CLPC WFI 停核及 `NativeMetal`/`Adreno740` 优化的 R1–R12 本地实机验证（1524 静态与 `5.6 m/s` 动态森林均达 `100–115.5 FPS`，原生 3K 稳 `60 FPS`，待合入上游）见 [SHENG_MC120_OPTIMIZATION_REPORT.md](../reports/SHENG_MC120_OPTIMIZATION_REPORT.md)。

---

## 1. 基线数据、源码瓶颈与决策预算

### 1.1 实测差距与单帧预算

- **固定森林 `renderDistance=8`（Fabric+Sodium+Lithium）**：
  - `1524×1016`：R16 实测 `79–83 FPS`，R15 峰段 `83.5 FPS`；稳定 120 FPS（`8.33 ms/帧`）须每帧净省约 **`3.7–4.3 ms`**。
  - 原生 3K `3048×1706`：R15 森林实测 `50–51 FPS`（峰值 `54.5 FPS`）；以 `50 FPS`（`20.0 ms/帧`）为基准，到 `90 FPS`（`11.11 ms`）须省 **`8.89 ms`**，到 `120 FPS` 须省 **`11.67 ms`**。
  - R16 Fabric 3K 实测 `60–62 FPS` 为**天际仰角**，Vanilla 3K 森林为 `22 FPS`；面板尺寸与游戏渲染尺寸须分开记录。
  - `1524×1016` 天际仰角 `110–115 FPS`（`17,810` 次 GPU 作业 `0 > 16 ms`、`99.3% < 8 ms`）仅代表管线吞吐上界样本，单作业耗时不能替代整帧 GPU 耗时或显示端 latch 周期。

### 1.2 已确认源码与实机卡点

1. **软/硬双重温控降频（`UniXNU-sheng/package/CpuFreqProbe.cpp`）**：
   - 须分开记录软件投票与硬件交付频率：R16 `1524-qos2` 中段 `d0/d1/d2` 投票为 `2016 / 1401.6 / 1478.4 MHz`，硬件读回 `2016 / 1401.6 / 1708.8 MHz`（`d1/d2` 被 `thermalCapPercent()` 压到 50%，`d0` 仍满频 2.016 GHz 占热预算）；`1524-qos` 中段 `d1/d2` 投票满频 `2803.2 / 2956.8 MHz`，硬件读回被 LMh 压至 `2188.8 / 2476.8 MHz`。
   - `thermalCapPercent()` 在任意 TSENS 传感器触发 `over_any != 0` 时即对全 CPU 域施加 75% 上限，`90–95 °C` 线性降至 50%，`≥ 95 °C` 锁 50%；`boostAdmitted()` 因 `85 °C / 78 °C` 锁存与 `over_any` 一票否决导致 R16 全程 `boost_active = 0`。需注意 X3 从 `2.957` 到 `3.187 GHz` 的理想频率增幅仅 `7.8%`，单靠 Turbo 无法填补 `3.7–4.3 ms` 缺口。
2. **GPU 双地板与 Method 21 计数缺口（`GpuPowerProbe.cpp` / `CpuFreqProbe.cpp`）**：
   - `GpuPowerProbe.cpp` 在 `dispAgeNs <= 250 ms` 且 `sumBusy >= 3%`（`displayBound`）时直接投票 `kGpuTop = 8 (680 MHz)`，并硬编码 `activeFloor = 6 (550 MHz)`；叠加显式 `gpu-dcvs-min=8`，在 CPU-bound 场景白耗 SoC 热预算。
   - `UniXNU-sheng:main` 的 `CpuFreqProbe.cpp` 中 `gpuSubmitCount()` 仅统计 `native_adreno_method_stats[5][0] + [19][0]`（且数组声明为 `[20][4]`），未覆盖 NativeGPU 的 Method 21 (`SubmitNative`)。
3. **2-Cluster 调度与 `edge-pe-spill=1` 满载失配（`zzyf-sheng-amp.patch` / `zzzzzzzzzzz-sheng-edge-matrix.patch` / `sheng-edge-prime-cpu.patch`）**：
   - XNU 将 `4×Gold` 与 `1×Prime (CPU 7)` 混在单一 `PSET_AMP_P`；`edge-prime-cpu=7` 仅在 `sched_pick_idle_cpu()` 挑选空闲核时生效，8 核满载时无法阻止后台/Server/JIT 占用 CPU 7。
   - `edge-pe-spill=1` 开启全局 `P -> E` `weighted_spill`，过载时将前台/渲染线程溢流至 A510 并把 E 核拉满 `2.016 GHz`。`arm64-ui-critical-tg-ageout.patch` 未覆盖 OpenGL/GLFW 游戏渲染线程。
4. **JVM 双主线程与图形提交/缓存热点（`NativeMetal` / `Adreno740`）**：
   - R16 `1524-qos2` 5 s 采样中，`com.apple.main-thread`（Render）活跃 `87.5%`，`Java: Server thread` 活跃 `99.1%`（落后 41 ticks），`C1/C2` 合计 `43.7%`。后续符号化采样须标明运行号与 PID，并将 JIT 生成游戏代码耗时与编译器线程 CPU 耗时分开计费。
   - R16 实测 MC 稳态 `221 / (221 + 102) = 68.4%` 的 pass 个数落入 `SYSMEM`。源码审查确认上游 `UniXNU/NativeMetal`（`f884d7ea`）存在以下候选降级条件：`cpp/pm4-a740/src/emitter.cpp:2121–2139` 的 `a740_high_tile_color_early`（`total_tiles > 4` 且含持久化 color 附件）与 `cpp/pm4-a740/src/gmem_a740.cpp:630–652` 对 `D32S8`/`S8` 必须 `NM_LAYOUT_TILED_6_3` 的约束；各条件实际触发占比及累计 GPU 毫秒贡献尚待 `a740-pass-cost=1` 逐 pass 统计确认，不能仅凭 pass 总数定论。
   - `Adreno740` 在 `6,130` 帧内发生 `10,212` 次抢占切换（按 `1.67 × 100–222 µs` 计普通切换约 `0.17–0.37 ms/帧`），须与 Run 4 3K 单次 `6.1 ms` 超时触发 `1.3 s` 恢复的长尾分开定位；Vanilla 3K 下 Method 21 `publish` 阶段飙升至 `~1.37 ms/submit`。

### 1.3 ACK / QTI 机制融合与拟议开关总表

| 阶段 | 拟议开关（均 `[待合入]`，默认 `0`） | 借鉴 ACK / QTI 机制 | 目标仓库与源码落点 | 量化晋级门槛 |
| --- | --- | --- | --- | --- |
| P0 | `frame-trace=1` | ftrace / perfetto 跨队列帧追踪 | `UniXNU-sheng`、`Adreno740`、`GopFramebuffer` | 丢样率可报告，CPU/等待/GPU/latch 全链可关联 |
| P0 | `frame-submit-v2=1` | 跨驱动版本化提交快照 | `Adreno740`、`CpuFreqProbe.cpp` | 覆盖 Method 5/19/21，无越界与回绕误差 |
| P0 | `gpu-frame-dcvs=1` | KGSL `msm_adreno_tz` 帧截止治理 | `GpuPowerProbe.cpp` | CPU-bound 场景 GPU 顶频驻留降 `≥25%`，桌面零新增漏帧 |
| P0 | `soc-frame-budget=1` | Linux IPA PID 功率分配 + Energy Model | `ThermalProbe`、`ThermalLevel`、`CpuFreqProbe`、`GpuPowerProbe` | 热稳态关键路径单帧缩短且不越结温/外壳/电池护栏 |
| P0 | `lmh-feedback=1` | `qcom-cpufreq-hw` LMh 反馈 + `thermal_pressure` | `CpuFreqProbe.cpp`、`ThermalProbe.cpp` | 持续限频时冻结积分、软着陆退票、回馈有效容量 |
| P0 | `prime-pulse=1` | QTI 门控单核短脉冲 Boost | `CpuFreqProbe.cpp` | 占空 `≤10%` 试跑，仅在实测降帧时间且无 LMh 恶化时保留 |
| P0 | `edge-frame-role=1` | WALT `pipeline`/`colocation` + `uclamp` 语义 | `UniXNU` (`sched_clutch`/`sched_edge`)、`UniXNU-sheng` | 分角色 runnable P95 降 `≥25%`、稳 20 TPS、切换无饥饿 |
| P0 | `idle-comp-frame=1` | 帧预算感知后台回收节流 | `UniXNU` (`vm_pageout.c`) | 降低运行期压缩线程抢核且保留 jetsam/紧急回收 |
| P1 | `fabric-frame-vote=1` | QTI `memlat` / `bw_hwmon` 多档带宽仲裁 | `CpuFreqProbe.cpp` | L3×DDR 二因素实测净收益，共享 TCS2 零超时回归 |
| P1 | `a740-pass-cost=1` | 硬件代际成本模型 GMEM/SYSMEM 选路 | `NativeMetal` (`emitter.cpp`、`gmem_a740.cpp`) | 3K GPU 临界链 P95 降 `≥15%`，逐像素零回归、`Obs5Bench 9/9` |
| P1 | `gpu-submit-pack=1` | 提交合批（保留逻辑 CB 语义） | `NativeMetal`、`Adreno740` | 物理 Method 21 提交降 `≥30%`，输入到显示 P95 不增 |
| P1 | `gpu-import-range=1` | 范围化脏缓存维护 | `Adreno740` (`NativeAdrenoPublish.cpp`/`Submit.cpp`) | Vanilla `publish` P95 减半，跨进程 IOSurface 压测零差异 |
| P1 | `gpu-ring-budget=1` | KGSL ring 预算与抢占节制 | `Adreno740` (`NativeAdrenoPreempt.cpp`) | 切换/帧降 `≥25%`，WS P99 与音视频无退化，恢复演练通过 |
| P2 | `edge-three-pset=1` | ACK EAS 3-cluster 容量建模与热压力回馈 | `zzyf-sheng-amp`、`edge-matrix`、`sheng-edge-prime-cpu` | 相对双 pset 热稳态 Render runnable P95 再降 `≥15%` |
| P2 | `display-direct-lease=1` | SurfaceFlinger HWC 全屏直扫租约 | `GopFramebuffer`、`WindowServer` 协商路径 | 输入到显示 P95 省 `≥1 ms`，进出全屏零撕裂/泄漏 |

---

## 2. P0 · 建立帧级观测并将热预算交给关键线程（目标：1524 森林稳 120 FPS）

### 2.1 全链路帧关联观测（`frame-trace=1` `[待合入]`）

- 每 CPU 定长环形缓冲记录：`frame/present ID`、线程 `runnable → running` 延迟、CB/queue/fence、`publish` 分段耗时、GPU start/end、`WindowServer` 合成起止与 `GopFramebuffer` 实际 latch 时间戳。
- 跨队列以 fence ID 关联，统一时间基准并报告丢样率；分别结算 CPU 自耗、锁/IO/fence 等待与跨帧重叠时间。
- 仅在同进程同时间窗内统计每帧提交数（如 `688.2 sub/s ÷ 110–115 ≈ 6.0–6.3` 须剔除 `WindowServer` 混计）。
- 按 PID 与 ring 拆解 `10,212` 次抢占，将普通切换（`~0.17–0.37 ms/帧`）与 `6.1 ms` 超时至 `1.3 s` 恢复事件彻底分离归因。

### 2.2 拆除双重硬地板与修复 Method 21 计数（`frame-submit-v2=1`、`gpu-frame-dcvs=1` `[待合入]`）

- **`frame-submit-v2=1`**：在 `Adreno740` 与 `CpuFreqProbe.cpp` 之间共享带结构体长度与版本号的提交快照，同时覆盖 Method 5/19/21；先核对生产端布局再改读取端，杜绝原 `[20][4]` 声明的越界风险、重复计数与复位差分回绕。提交计数只用于唤醒采样，不再粗暴锁全核高频。
- **`gpu-frame-dcvs=1`**：先单独 A/B 验证移除显式 `gpu-dcvs-min=8`，再在 `GpuPowerProbe.cpp` 中替换 `displayBound` 无条件顶票（`680 MHz`）和固定 `activeFloor`（`550 MHz`）。依据 fence 剩余时间、预测 GPU 工作时长和队列积压选择可赶上 latch 的最低 LUT 档；连续富余 4 帧降一档，出现排队或违约立即升档。显式用户下限保留生效并入日志，热上限始终高于性能下限。

### 2.3 分域功率分配器（`soc-frame-budget=1` `[待合入]`，融合 Linux IPA + Energy Model）

- `ThermalProbe` / `ThermalLevel` 发布带时间戳的各域传感器读数、trip 状态、温升斜率与有效位。
- 由单一 workloop 统一持有 `d0/d1/d2/GPU/L3/DDR` 的策略投票，避免多路治理器互抢功耗墙。
- 每 `100 ms` 以板级热平衡标定的持续功耗为基线，取结温、外壳、电池三者最紧余量运行饱和 PI（带抗积分饱和与升档速率限制）。
- 按 OPP、活动核数与利用率拟合增量 mW（共享电压轨联合标定；电池电流仅用于固定亮度与充电状态下的整机差分对照）。按“每升一档可缩短的关键路径 µs / 增量 mW”分配额度，同时为 Server tick、音频、显示和内存回收保留最低服务量；未校准模型仅影子运行。
- **E 核甜点与优先级反转**：在合法 LUT 上向下扫描 `d0 (A510)` 1–3 档，以整机每 tick 能耗、Gold 排队和漏帧确定甜点顶频。MC Render 排队且 GPU 有余量时优先保 `d2 (X3)` 再保 `d1 (Gold)`；原生 3K GPU 饱和时反序优先保 GPU 与显存带宽。
- **硬件安全红线**：原 `over_any` 对应传感器全部确认前保留现行安全 cap，仅在板级热区映射与持续功耗验证后替换常规调节段；`BootWatchdogPolicy`、TSENS 硬 trip、PMIC/电池保护与固件 LMh 一律原样保留。传感器陈旧/失效、温升斜率异常、越过电池/表温阈值或持续 LMh 触发时立即撤票回退原策略。实机测试仅使用 RAM `fastboot boot`，严禁写 UFS。

### 2.4 LMh 软着陆闭环与 X3 短脉冲 Turbo（`lmh-feedback=1`、`prime-pulse=1` `[待合入]`）

- **`lmh-feedback=1`**：初版轮询已验证的 `REG_DOMAIN_STATE` 解码，同步记录 `vote`、`delivered`、限频来源与持续时长。持续交付低于请求且 LMh 确认时，冻结 PI 积分、下调调度器可用容量并逐档退票。仅在核实 `sheng` 设备树中断路由、触发类型、清除语义与休眠唤醒恢复后，才接入 `dcvsh-irq`（SPI 30/31/19）；中断处理仅记事件，由延迟工作读取退避并重开，中断风暴自动降级轮询。
- **`prime-pulse=1`**：仅在既有 `boostAdmitted()` 通过、`d2` 具备认证 Turbo OPP 且 Render 临近帧截止时，尝试单帧周期短脉冲（初始占空比 `≤10%`）；一旦出现 LMh、热告警或反馈无收益立即撤销，全程记录准入拒绝原因与实际 Turbo 驻留。

### 2.5 双 pset 阶段帧角色租约与满载抢占（`edge-frame-role=1` `[待合入]`，融合 WALT `pipeline` + `uclamp`）

- P0 先保留现有 E/P 两个 pset，降低内核变更风险。
- 通过可信前台窗口归属、连续 present 节律及阻塞/唤醒因果链交集，向特定线程签发短租约（记录稳定 task/thread 标识、role、deadline、expiry）；切后台、退出或连续两帧无活动立即撤销。GL 提交代理线程与 `WindowServer` 分别归因，**禁止按 `java` 进程名整体提权整个 JVM**。
- **角色放置与抢占**：Render 首选 CPU 7（X3），满载时借现有优先级/AST 重调度将低优占用者迁往 Gold（CPU 3–6）；Server 首选 Gold，逼近 `50 ms` tick 截止时临时抬升服务下限；JIT、并发 GC 与压缩工作按闲置容量放入 Gold/E。保留 STW 进展、锁持有者优先级继承、音频 RT 与 `WindowServer` 截止优先级；热退频或排队过长允许迁出，限制每帧迁移次数，禁止永久独占核。

### 2.6 内存压缩节流与 JVM / 游戏侧优化（`idle-comp-frame=1` `[待合入]`）

- **`idle-comp-frame=1`**：`34 万–142 万页 × 4 KiB` 为累计压缩流量，先关联压缩/解压速率、进程 footprint、换页与压缩线程 on-CPU 时间。`vm_pageout` 仅对**主动 idle-compress** 按帧余量限额，每批后重查内存压力；一旦触及 `free/min`、compressor 空间吃紧或回收积压，立即恢复原路径并放开 Gold，完全保留 jetsam、紧急回收与系统换页。
- **JVM 固定基线对照**：锁定 G1GC、同一 arm64 JDK 与世界存档并预生成区块，分别测冷启与预热后稳态 C2；按 live set 与原生/`WindowServer` 余量扫描 `-Xmx`，以 `-XX:CICompilerCount=2` 对照默认值并监测编译队列，记录 GC pause P99、MSPT、吞吐、RSS 与 swap。仅当本机 arm64 JDK 实测支持时再独立评估分代 ZGC / Shenandoah（并发 GC 同样消耗 Gold 算力）；单路共享内存不启用伪 NUMA。
- **Minecraft Mod 逐项单变量 A/B**：在固定 `Sodium + Lithium` 基线上逐一加入 `ImmediatelyFast`（测 draw call 批次数与 JNI 占比）、`EntityCulling`（测可见实体与 CPU 剔除开销）、`FerriteCore`（测 live set 缩减），每次核对 `1.21.4`/Fabric 兼容性与逐像素画面。仅在区块生成阻塞 Server 时以受限 worker 试 `C2ME`；`ModernFix` 按补丁兼容性独立验测。下调 `simulationDistance` 或动态分辨率单列为体验档，禁止混入固定画质验收。

---

## 3. P1 · 原生 3K 冲 90–120 FPS 与桌面尾延迟收敛

### 3.1 L3 / DDR 细粒度仲裁与只读 PMU 校验（`fabric-frame-vote=1` `[待合入]`，融合 QTI `memlat` / `bw_hwmon`）

- 在 `CpuFreqProbe.cpp` 内以单一 BCM 仲裁器聚合 CPU、GPU、显示扫描输出及其他客户端的持续下限与突发带宽需求（始终保留扫描输出保底）。
- 依据实测 DDR/LLCC 字节与停顿对 OPP 的斜率，在原三档（`0 / 34.4 / 68.8 GB/s`）之间标定合法中间档；`MC0`/`SH0` 严格按 `cmd-db` 的 unit、位宽、VCD 与 commit 分组编码，`ACV` 仅在平台定义门限切换。`L3` 独立扫 LUT，带宽阶跃快升慢降，做 `L3 × DDR` 二因素对照。
- 沿用共享 TCS 2、`AppsSmmuLock` 与 `memBcmTcsComplete` 轮询，**严禁打开 `RSC_DRV_IRQ_ENABLE` bit 2**；发生超时立即恢复上次已确认安全票并终止试验。
- **PMU 先只读观测后接入**：按 `MIDR`/`PMCEID` 核实各核事件与计数器位宽，经既有 PMU 所有者预约并处理 multiplex 有效时间、绕回、跨核迁移与 idle。用 `L2D_CACHE_REFILL`、`MEM_ACCESS` 配 `instructions`/`cycles` 及可用 stall 计数作为访存强度代理（预取、写回、共享缓存命中与 GPU/DMA 会破坏直接换算 DRAM 字节的假设），须先与同芯片 LLC/DDR 计数及受控带宽阶跃交叉验证，再启用类 `memlat` 投票；计数缺损、争用或低置信度时回退基线。

### 3.2 按真实 GPU 耗时驱动的 GMEM / SYSMEM 选路（`a740-pass-cost=1` `[待合入]`）

- `68.4%` 仅为 pass 数量占比，不能盲目强转所有高 tile pass 回 GMEM（无 VSC 裁剪的高 tile pass 强转 GMEM 会放大顶点重放与 tile load/store 开销）。
- 在 `UniXNU/NativeMetal/cpp/pm4-a740/src/emitter.cpp` 最终决策点记录完整特征：降级原因（含 `a740_high_tile_color_early`、`gmem_a740.cpp` `D32S8` layout 限制）、有效 scissor tile 数、VSC/IB2、draw/顶点数、附件格式/采样、load/store/resolve、UBWC、framebuffer fetch/barrier、GPU 耗时与外存流量，**按累计 GPU 毫秒排序**。
- 保留高 tile、无 VSC、低复用 pass 走 `SYSMEM`；高 overdraw、附件反复读写且可在片上消化的 pass 优先 `GMEM`。仅对两条路径均合法的同签名 pass 做强制 A/B，比较 `tile replay + load/store` 与 `SYSMEM` 外存流量，稳定胜出的签名才进入成本表。
- 优先配合 GL 前端透明排序正确的批处理、兼容 pass 融合与无后继读取的瞬态附件 discard；严守 memoryless、`D32S8`、MSAA resolve、framebuffer fetch、可见性与别名同步门禁。

### 3.3 提交合批与范围化缓存维护（`gpu-submit-pack=1`、`gpu-import-range=1` `[待合入]`）

- **`gpu-submit-pack=1`**：将 GL 前端 / `NativeMetal` 的逻辑 CB 与物理 Method 21 分开计数；同 queue 在 admission 到 deadline 余量内打包，遇到强制 flush、跨队列事件、CPU 可见 fence、读回、present、`waitUntilSubmitted`、错误或容量上限立即封包，并按原逻辑 CB 语义准确派发 `scheduled`/`completed`/`error` 与资源回收。若 GL 前端每次 flush 都是可见边界，则转向游戏层 multi-draw 与持久 vertex ring，不破坏驱动契约。
- **`gpu-import-range=1`**：对 Vanilla 3K `~1.37 ms` `publish` 拆解锁等待、manifest 校验、`dc` 字节数与 barrier 占比。仅对身份、偏移与写代数完备的 Managed root 合并脏 cache line；首次导入、未知写入者、Shared 别名或所有权变化一律走全范围维护。严格分离 CPU→GPU 发布、反向 invalidate 与 fence 退休；缓存维护未成功不得提交或推进代数。

### 3.4 Ring 预算与抢占节制（`gpu-ring-budget=1` `[待合入]`，融合 KGSL 抢占策略）

- 保留 `WindowServer` 到期抢占权，按 context、ring、切换原因与等待 age 统计。
- 给游戏短批次执行预算，限制后台长 IB 独占时间，并在下一次 `WindowServer` latch 前预留切入裕量；仅对相同优先级且双方均有时间余量的请求合并切换。
- 保持 hangcheck/reset、上下文隔离与 SMMU/TZ 边界；发生抢占超时时采集完整 fence/IB 与恢复耗时，**严禁靠拉长 watchdog 掩盖超时**。

---

## 4. P2 · 架构级上限突破（三簇、全屏直扫与渲染器旁路）

### 4.1 真正 3-Cluster 异构调度（`edge-three-pset=1` `[待合入]`，融合 ACK EAS + `thermal_pressure`）

- 在 `zzyf-sheng-amp.patch`、`zzzzzzzzzzz-sheng-edge-matrix.patch` 与 `sheng-edge-prime-cpu.patch` 中明确分离物理 EPSS 域、逻辑 `cluster_id` 与 `pset_type`；首选 1 个 E 类 `E(0–2)` 加 2 个 P 类 `Gold(3–6)`、`Prime(7)` 共三个 pset，并在启动自检中验证同 P 类型维护两个独立 pset ID 的全链路安全性（数组边界、recommended/online 掩码、IPI、idle、hotplug、sleep/wake、负载均衡、RT fallback）；若不满足则保留双 pset 并在 P pset 内做容量选核。
- 每 `8 ms` 更新 runnable/running 窗口与 EMA；按每域实测 `IPC × 持续可交付频率` 归一化算力，且只扣除一次 LMh/热损失；类 `uclamp` 的角色 min/max 仅约束放置与投票。过载时以最早完成时间（排队 + 执行 + 迁移）决策，有余量再按能效曲线节能。
- **合规 Edge 矩阵**：首版对所有 timeshare bucket 复制相同的 6 条有向边（跨类型沿用已验权重/许可，`Gold ↔ Prime` 按同型基线，保留自边与 fixed/RT 特例），逐边逐 bucket 运行当前分支的 `sched_edge_config_verify_non_decreasing_qos_strictness`（以相邻 bucket 相等为单调起点）。角色差异由 TG/bucket 推荐与选核实现，禁止靠翻转单个 bucket 的全局 `weighted_spill` 制造优先级。

### 4.2 全屏独占直扫租约（`display-direct-lease=1` `[待合入]`）

- `WindowServer` 与 `GopFramebuffer` 仅对全屏、无遮挡、且尺寸/色域/格式/stride 均匹配硬件 scanout 能力的 surface 协商直扫租约，严格配套 acquire/release fence、vblank 原子翻页、代数校验与旧 BO 退休。
- 出现任何叠层、录屏、色变换、通知、窗口缩放或休眠时立即无缝退回 `WindowServer` 合成，遵守受保护内容策略与 Seatbelt 约束。

### 4.3 独立渲染器旁路原型（单独立项，不耦合内核主线）

- 先构建固定区块 terrain-only 回放，对两条候选做等画质对比：
  1. `VulkanMod / LWJGL → MoltenVK → NativeMetal`（须评估 Vulkan portability 子集与着色器转换开销）；
  2. `JNI → 原生 Metal 批量地形后端`（须实现材质、透明排序、同步、UI 与 Mod 互操作；LWJGL 本身不提供完整游戏 Metal 渲染器）。
- 两条路线均须验证 arm64 native 库、设备特性与缓存复用；仅当相对等画质 GL 路径单帧净省 **`≥ 2 ms`** 且全屏正确性通过时才扩展范围。

---

## 5. 实机 A/B 验收方法与发布门禁

### 5.1 控制变量与采样要求

- 锁定各仓库完整 SHA、Mod/JDK 版本、JVM 堆配置、屏幕亮度、充电与环境温度、世界种子、实体数量与固定相机回放轨迹。
- 每个候选开关相对 R16 等画质基线跑至少 **3 对随机 AB/BA**，每轮含冷启、预热及 **`≥ 20 min` 热稳态**（若温度仍在爬升则延长至热平衡）。
- 覆盖场景：静止稠密森林、连续转身、区块流入、原生 3K 森林、天际仰角、桌面窗口拖动、台前调度、控制中心与 Chrome 复杂页面。
- 按分钟输出各阶段 P50/P95/P99、unique display latch、重复/丢帧率、MSPT、能耗/帧、LMh 驻留占比、各域 `vote/state`、内存占用与输入延迟；起测温度一致，最终对全部通过的单开关做 `2×2` 交互组合回归。

### 5.2 提议验收门槛

- **`1524×1016` 稠密森林与桌面动画**：每个热稳分钟交付 **`≥ 118` 个独立显示帧/秒**，重复或漏 latch **`≤ 1%`**，帧生产 **`P95 ≤ 8.33 ms`、`P99 ≤ 10 ms`**；Minecraft 保持 **`20 TPS`、`MSPT P95 ≤ 50 ms`**。
- **原生 3K `3048×1706` 稠密森林**：先过 **`≥ 90` 独立帧/秒**、生产 **`P95 ≤ 11.11 ms`**（固定 120 Hz 面板下另报 `8.33 / 16.67 ms` 显示间隔直方图），再向同一 `120 FPS` 门槛推进。
- **一票否决回退条件**：重负载逐场景独立判定（静止画面不计）；出现任何逐像素回归、同步错误、抢占恢复回归、TSENS/电池热保护削弱、输入异常或 Seatbelt/安全回归立即回退。保留前须复核空闲功耗、休眠唤醒、内存压力、`WindowServer` 与音频公平性。
- 主机单测、RAM 镜像构建与实机结果按 [CONTRIBUTING.md](../CONTRIBUTING.md) 分栏登记至 [TODO_TRACKER.md](TODO_TRACKER.md)（未经自测通过的代码 PR 一律保持 `Draft`）。

---

## 6. 机制参考（移植前须核对本分支 ABI 与设备树）

- [Linux IPA (Power Allocator)](https://docs.kernel.org/driver-api/thermal/power_allocator.html)
- [Linux EAS (Energy Aware Scheduling)](https://docs.kernel.org/scheduler/sched-energy.html)
- [QCOM CPUFreq HW (`qcom-cpufreq-hw.c`)](https://github.com/torvalds/linux/blob/master/drivers/cpufreq/qcom-cpufreq-hw.c)
- [QTI `memlat` Governor (`governor_memlat.c`)](https://android.googlesource.com/kernel/msm/+/refs/heads/android-msm-redbull--s-beta-1/drivers/devfreq/governor_memlat.c)
- [XNU `sched_clutch` / `sched_edge`](https://github.com/apple-oss-distributions/xnu/blob/main/doc/scheduler/sched_clutch_edge.md)
- [VulkanMod](https://github.com/xCollateral/VulkanMod) · [MoltenVK](https://github.com/KhronosGroup/MoltenVK)
