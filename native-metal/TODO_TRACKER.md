# `NativeMetal`（Adreno 740）桌面渲染进度与性能优化跟踪表

> **Language**: 简体中文 | [English](../en/native-metal/TODO_TRACKER.md)

- **更新时间**：2026-12-04
- **硬件安全限制**：`sheng` 仅使用 RAM `fastboot boot` 与只读 TWRP `dd`，禁止刷写或擦写 UFS
- **适用实机基线**：Xiaomi Pad 6S Pro（`sheng`，8 / 12 GiB，SM8550-AB，Adreno 740 `chip_id=0x43050a01`，`3048×2032 @ 120 Hz`），macOS 27.3 `26C5035r`
- **关键启动参数**：`gpu-metal=1 fb-gpu=1 fb-bgra=1 gpu-dcvs=1 gpu-addon=1 gpu-owned-coherent=1 ci-mps=0`（默认 `gpu_backend = "native"`）；120 Hz 实机基准详见 [NATIVE_METAL_BRINGUP_REPORT_2026-11-30.md](NATIVE_METAL_BRINGUP_REPORT_2026-11-30.md)
- **上游代码基线**：`UniXNU/NativeMetal` 分支 `feat/a740-bringup`（PR `#1`–`#18` 合入点 `e27eb323b04fa9c914827677c4e6a0851dbb6392`，其后已推送 `nm01`–`nm04a` 变基提交 `9cc52aebfe88761726d0b4e37b3d7eb4735fc74b` 与测试工具路径清理 `87877edc491c869bff5288178ee4d6609bce562b`；早期 PR 开发基线 `ed1ac63e`），Mesa 编译器锁版本 `85fda3b36405bcaea8bffc64aa4f2651dc90770d`
- **对标参考**：[README.md](README.md)（120 Hz 三档验收门槛）、[M2V_REFERENCE_BASELINE.md](M2V_REFERENCE_BASELINE.md)（`m2v` 实测帧率/延迟/内存基线）、[NATIVE_METAL_BRINGUP_REPORT_2026-11-30.md](NATIVE_METAL_BRINGUP_REPORT_2026-11-30.md)（`nm01`–`nm04a` 实机优化报告）

---

## 1. 当前总体状态

### 桌面渲染与核心应用正确性收敛（Phase 3 / Phase 4 功能闭环）

- 进度状态：已合并（`UniXNU/NativeMetal#1`–`#18` 共 18 个 PR 已合入 `feat/a740-bringup` `e27eb323`，并已基于该合入点完成 `nm01`–`nm04a` 120 Hz 优化迭代并推送至 `87877edc`；另有少量 macOS 27 选择器与 CoreImage SPI 增量改动待按需对齐）
- 验证结果：构建：通过（macOS 27.3 `arm64e` release 驱动包，`air_cache_entries = 296`，零 `m2v`/`Turnip` 运行时依赖）；单测：通过（各 PR 对应 Rust `metal-plan` / `pm4_a740_test` ASan+UBSan / 实 Mesa `test_air_v6_unit` ASan+UBSan / ObjC++ 语法检查全过）；实机：通过（`sheng` 单轮实机验证）
- 证据类型：单轮实机（功能/视觉核验 + 裸 Metal / CoreAnimation / CoreImage 硬件微测）；120 Hz 显示端量化帧率（`GopFramebuffer` `CTL_FLUSH` FPS / P50 / P95 / P99 / Wired 占用）**未记录**，列为 Phase 5 首要 TODO
- 结果：
  - 桌面全链路渲染正常：菜单栏透明、Dock 玻璃底板与全部图标、窗口圆角与阴影、音量 HUD、控制中心图标、Music 界面、Safari 网页与中文地址栏均无斜线、无空白方块、无缺失矢量。
  - 硬件微测通过：`MTLVertexFormatFloat2 -> float4` 中心像素读回 `(0.062500, -0.062500, 0.000000, 1.000000)`（匹配 Apple Silicon）；原生 `512×512` `CAShapeLayer`（默认及 `CA_DISABLE_GENERIC_SHADERS=1`）`inside_blue = 30172/30171`、`outside_nonwhite = 0`；`get_num_samples()` 在 `1× / 2× / 4×` 读回 `1.000 / 2.000 / 4.000`；`8 bpp` 私有纹理采样 `8/8` 格式通过；`CoreImage` 滤镜 `7/7` 非零；`32` 个自重叠帧缓冲读取三角形全部累加为 `32/255`；`300×150` 未对齐线性目标 `4× MSAA` 清除返回 `status 4`。
  - 系统健康：`WindowServer` `runs = 1`，驱动 `runtime-stderr.log` 0 报错，Safari/WebKit 统一日志 `ANGLE: ERR` **0 条**，`MTLFunctionStitching` / `Metal library creation failed` **0 条**，无新增 `.ips` 崩溃。
- 下一步：推进 `UniXNU/NativeMetal` 待合并 PR 合入与基线对齐，随后进入 Phase 5（120 Hz 量化基线采集与系统性性能优化）。

### 2026-12-01：桌面回归修复与下游进度逐项上游化（`#20` 起）

- 进度状态：待合并（[UniXNU/NativeMetal#20](https://github.com/UniXNU/NativeMetal/pull/20)–[#29](https://github.com/UniXNU/NativeMetal/pull/29) 已提交，见 §2；其余下游提交按“小而独立、上游确有同样问题”的顺序继续拆分提交）
- 背景：下游分支（基于 `ed1ac63e`）在 `sheng` 上出现台前调度窗口缩回再恢复后丢 UI、玻璃层内容消失。统一日志里 WindowServer 每次开机有数百个命令缓冲区因 `nm_pm4_a740_emit_batch_inprocess status=-12` 整批丢弃。下游加了 emit 失败定位（记录 `file:line` 并转储失败批次），转储批次在主机回放全部复现，根因是 SYSMEM 帧缓冲读取路径把附件的 `array_pitch_bytes = stride × height` 交给描述符打包，UBWC 单层视图因此被拒（见 `#20`）。修复后同一设备开机日志 emit 失败 0、命令缓冲错误 0，台前调度与玻璃层恢复正常。
- 验证结果：构建：通过；单测：按各 PR（`#20`、`#21`、`#26` 有新测试并先红后绿；ObjC 改动因上游无 ObjC 测试框架仅做语法检查）；实机：下游同改动通过，移植到 `feat/a740-bringup` 的版本均未上机
- 证据类型：单轮实机（下游） + 构建/单测（移植版）
- 对照测量（下游，单轮实机，不入任何代码仓）：
  - 工具：自写 `nm-gpubench`。`Obs5Bench` 未公开，按 [M2V_REFERENCE_BASELINE.md](M2V_REFERENCE_BASELINE.md) 的场景描述用 ObjC++/Metal 重写，管线预建，每次一个命令缓冲；负载与 `Obs5Bench` 不同，绝对值不能与该基线直接比较。
  - 条件：Xiaomi Pad 6S Pro `sheng`，macOS 27.3 `26C5035r`；两套镜像内核、Data 种子、启动参数（含 `gpu-owned-coherent=1 vsync-fixed=1 gpu-dcvs-min=8`）一致，只差 GPU 用户态。
    - NativeMetal：下游驱动（等于 `#20` 修复 + 可选 GPU 时间戳）。
    - m2v：`UniXNU/AdrenoMetal` `main` `a4f768f` + 开放 PR `#79`–`#84`，以及 `UniXNU/UniXNU` `main` `4765758` + PR `#338`、`#346`。
  - 指标：每套 5 轮 × 60 次，取每轮 P50 的中位数。GPU 时间两边都取命令缓冲首尾的 `CP_ALWAYS_ON_COUNTER`（NativeMetal 用可选时间戳，m2v 用 Vulkan 时间戳）。

    | 场景 | NativeMetal GPU / 墙钟 ms | m2v GPU / 墙钟 ms |
    | --- | --- | --- |
    | `pass_fusion_plain_1k`（1K，4 pass） | 0.150 / 0.319 | 0.256 / 0.497 |
    | `fetch_blend_heavy`（720p，64 次帧缓冲读取 draw） | 11.01 / 11.44 | 11.00 / 11.60 |
    | `blur_chain_offscreen`（3048×2032，7 pass） | 5.94 / 6.41 | 6.22 / 6.90 |

  - 正确性：NativeMetal 7/7 场景通过；m2v `fetch_blend_order`（单 draw 自重叠帧缓冲读取混合）每轮错 261,575 / 261,968 覆盖像素，与 [M2V_REFERENCE_BASELINE.md](M2V_REFERENCE_BASELINE.md) 记录的既有差异同类（该场景重叠更深）。轮间差 < 2%。
- 下一步：继续拆分提交下游其余改动（反射约束的 bindless 切片、`SB6_FS_TEX` 顺序、GPU 时间戳与基准工具、emit 失败诊断、AIR 编译器若干修复等）；BC1–BC7 与 PR `#19` 同值不同名，改为与 `#19` 协调。


### 2026-12-01（续）：其余下游进度整体移植、集成验证并提交（`#31`–`#60`、Adreno740 `#33`）

- 进度状态：待合并。
  - 其余各项都按“上游确有同样问题/缺口”逐项核对后重新移植。决定不提的有：Mesa 初始化加锁（Mesa 已线程安全）、CoreImage 拼接常量（上游复现不出）、分桶 BO 缓存、scratch 复用、完成路径合并、MTLCompiler 回复缓存（在上游收益可忽略或与已有机制重复）。BC1–BC7 与 `#19`/`#30` 重合，不提。
  - 交叉合并说明写在各 PR 的 “Merge notes” 里：函数克隆要复制的新 ivar、air-to-nir `kRevision` 递增、测试辅助函数去重等。
- 提交前查重：上游新开的 `#30`（A750 AAA bringup）逐项按内容核对，与本批无重复，只有文本冲突；它的 `ACCESS_CAN_REORDER` 作用于 `load_global`，本批 `#44` 作用于 SSBO/常量缓冲，两者互补。
- 验证结果：
  - 构建：通过。
  - 单测：通过。集成分支（`feat/a740-bringup` `87877ed` + `#20`–`#60`）上，`cargo test` 89/0、`pm4_a740_test` ASan/UBSan、ObjC 主机测试 27/0（含实 Mesa）、实 Mesa `test_air_v6_unit` 26/0、`arm64e` `-O3 -Werror` 编译均通过。
  - 实机：集成镜像单轮通过（各 PR 未单独上机）。
- 证据类型：构建/单测 + 单轮实机（Xiaomi Pad 6S Pro `sheng`，macOS 27.3 `26C5035r`，集成镜像）。
- 实机结果：
  - 用户目视台前调度、玻璃层、静止与拖窗：无回归。驱动 emit 失败 0、命令缓冲错误 0。
  - `nm-gpubench` 5 轮 × 60 次全过，GPU p50 与 `#20`–`#29` 时期的下游驱动对比：
    - `fetch_blend_heavy` 11.0 → **3.85 ms**（m2v 11.0 ms）。推测主要来自 `#44`，与 `#33` 未拆开验证。
    - 1K 融合 0.151 ms、3K 模糊链 5.96 ms，持平。
  - 共享纹理句柄往返成功（`#51`）；四种 16 位格式清屏读回与 Apple M5 逐值一致（`#34`）。
  - Method 21 16834 次提交 0 失败（`#60` + 同格式下游内核）；WindowServer 8 个线程实时优先级 79R（`#58`）。
- 未解决：Music 图标以 IconServices 未缓存的尺寸重新渲染时，有散落白色斑点，Apple GPU 渲染干净。来源（本批还是基线）尚未二分。

### 2026-12-02：40 个分散 PR 精简整合为 3 个子系统 PR（`#61`–`#63`），并合入四项新定位实机缺陷修复

- 进度状态：待合并（[UniXNU/NativeMetal#61](https://github.com/UniXNU/NativeMetal/pull/61)、[#62](https://github.com/UniXNU/NativeMetal/pull/62)、[#63](https://github.com/UniXNU/NativeMetal/pull/63) 与内核配套 [UniXNU/Adreno740#33](https://github.com/UniXNU/Adreno740/pull/33)；原分散提交的 `#20`–`#29`、`#31`–`#60` 共 40 个 PR 已关闭并逐一链接至对应整合 PR，降低审查与合并冲突开销）。
- 新增定位与修复（均已实机闭环验证）：
  1. **`GBGR422`/`BGRG422` 4:2:2 纹理拷贝失败（`#62`）**：`emitter.cpp` 拷贝格式表缺 4:2:2 导致 `copyFromBuffer:...toTexture:` 报 `UNSUPPORTED_FEATURE`；按 Turnip 线性 16-bit 布局以 `FMT6_8_8_UNORM` 原样搬移。
  2. **`VTMTSComputeFunction` 间接局部数组 `a0.x` 寄存器冒险与 IB1 段尾缓存清理 / 非整组 `dispatchThreads:`（`#61` + `#62` + `#63`）**：开启 `force_indirect_unrolling |= nir_var_function_temp` + 兜底 `nir_lower_indirect_derefs_to_if_else_trees` 将局部间接数组降为 SSA（`0 a0.x`），根除 HEIF 解码品红/绿点行；补齐 IB1 段尾/批尾 CCU+Blit 缓存清理（`CCU_RESOLVE_CLEAN` + `CACHE_FLUSH7`）、无模板平面关模板、非整组 `SP_CS_NDRANGE_1/3/5/7`、根 BO 跟踪与含屏障计算核 `max_waves` 工作组上限反射。
  3. **桌面 `BC1–BC7` 14 格式与非整块区域上传（`#62` + `#63`）**：采用与 `#19`/`#30` 相同的枚举值与命名（`130..153`）以利协调，并放宽块压缩 `replaceRegion:` / `getBytes:` / blit 的区域尺寸限制（仅要求原点块对齐且不越出层边界），匹配 Apple Metal 与 Photos `4080×240` BC7 缩略图图集（如 `240×150`、`120×90`）上传行为。
  4. **PM4 `NM_CMD_BIND_RENDER_PIPELINE` 漏清 `pstate.last_pf_valid`（`#62`）**：`emit_render_pipeline_state[_dynamic]` 在 SDS/非 SDS、GMEM/SYSMEM 下均会内联重置 `SP_PS_INITIAL_TEX_LOAD_CNTL(.count = 0)`，原代码仅清 `last_dbias_valid` 漏清 `last_pf_valid`，导致同一渲染通道切换到另一条共享相同 `NmFsPrefetchPayload` 的管线（如 Photos `Tungsten` 精灵管线或 `IconRendering` 图层）时 `NM_CMD_SET_FS_PREFETCH` 被省略、片元读未初始化 SP 寄存器垃圾。补上 `pstate.last_pf_valid = false;`（保留同管线早退 elision）后彻底恢复。
- 验证结果：
  - 构建：通过（macOS 27.3 `arm64e` release 驱动包，`objc_sync_imports = 0`，`air_cache_entries = 308`；`#61` 零 Mesa C-ABI + `#62` 全量 `pm4-a740` `arm64e -O3 -fno-exceptions -Werror` + `#62` 对上游 `NativeAdrenoMetalV2.mm` 兼容语法检查均通过）。
  - 单测：通过（`#61` 真实 Mesa `85fda3b36405` `test_air_v6_unit` ASan/UBSan **27/27 `failures=0`**；`#62` `verify_schemas.py` 4 schemas / 34 structs、`pm4_a740_test` + `compiler_shim_test` + C11 CABI ASan/UBSan、Rust 工作区 **92/92** `-D warnings` + `host-mock` 通过；`#63` `run_objc_tests.py` mock-AIR **29/29** + 真实 Mesa **30/30** 通过）。
  - 实机：通过（`#63` 零字节差异驱动树在 Xiaomi Pad 6S Pro `sheng` / SM8550 / Adreno 740 / macOS 27.3 `26C5035r` RAM `fastboot boot` 全项验证通过）。
- 证据类型：构建/单测 + 单轮实机（Xiaomi Pad 6S Pro `sheng`，macOS 27.3 `26C5035r`）。
- 实机结果：
  - 目视确认 `Photos.app` 相册网格缩略图（BC7 图集 + 多 PSO 精灵）与双击原图、活动监视器小图标、App Store 商品图、台前调度与玻璃层全部恢复正常；`Photos` 驱动统一日志 0 报错，0 GPU / `WindowServer` / `Photos` `.ips` 崩溃。
  - 实机探针全绿：多 PSO 预取切换探针（`single_b` / `same_pf_switch` / `via_nopf_switch` / `diff_pf_switch` / `cull_change_same_pso`）**5/5 `bad=0/4096`**；`bc_partial_region`（`120×90` / `90×120` / `121×61`）**3/3 `status=4`**；`bc_sample_quad` **5/5 `0/2280`**；`icon_render` **8/8**（`Music 7`、`Activity Monitor 16`、`Photos 32`、`Safari 13`）；`VTPixelTransferSession` 1:1（30 轮）与缩放重采样 **0 坏点**。

### 2026-12-04：`sheng` 8 GiB NativeGPU TestTodo（R1–R16）全量收口与 OpenGL-over-Metal / Minecraft 优化闭环

- 进度状态：已完成本地集成与全量实机验证（本地未推送；`UniXNU/NativeMetal` `feat/a740-bringup` `b264bf8ccf73ffe14d78b48840560445136d9624`、`UniXNU/UniXNU` `main` `816e8d19003b18ecbe725540bd62783030330f19`、`UniXNU/Adreno740` `main` `f85a890caf297b51ea38b83c46a9a0632219a6f1`、`UniXNU/UniXNU-sheng` `main` `d5dc6ea1fd1ad4371317ecbd437c55bccba58e7d`、`UniXNU/uefi-sheng` `sheng` `3dccc855218fff19cf23f80320f5d407f640d623`；详细分项验收见 [../reports/TestTodo.md](../reports/TestTodo.md)）。
- 核心落地项：
  1. **启动物理内存与系统内存治理**：`hw.memsize` 稳定推进至 **`7,699.5 MiB`（`8,073,469,952 B`、`+326.1 MiB`）**，`29` 段 outside 内存零 fault；结合 `air_cache.cpp` 索引 + `pread()`、惰性 `_airCompiler`、WS IOSurface LRU 裁剪与内核受限空闲压缩器，R14–R16 桌面与 Minecraft 后稳态总已用内存稳定在 **`2.935–3.385 GiB`**（`swap = 0/0`，Wired 末值 `~1.14 GiB` 不回弹）。
  2. **`v25` 离线种子包与 `195/195` 实机 ShaderCache 硬门禁**：`air-cache-v25.nmpack` 打包 `9,669` 条 `.nmir3`（`48.16 MiB`、`0` 崩溃）；`sheng` 实机一次通过 `195/195`（`0` 崩溃 / `0` 超时、Pass 2 `256/256` `100%` 磁盘复用），R14 / R16 跨重启与英文切简体中文复用稳定 `62,428 → 62,428`（`+0` 新增 `.nmir3` 落盘）。
  3. **Chrome 液态玻璃与桌面 120 Hz**：R16 `nm-desktop-r16`（简体中文 `zh-Hans-CN` 界面）实测 `chrome_complex_scroll = 49.97 FPS`（span `50.28 FPS`、`1.48%` 重复帧、`P50 = 16.767 ms`、`drops = 0`、`PASS`，较 `m2v` `43.80 FPS` 领先 `+14.1%`），`0` `exit(34)`；`Method 21` 降至 **`175 us/submit`**（`5,744` 次 `0` 失败）；`[gpu recovery]` `hangs=0, faults=0`，`[gpu preempt]` `2,138/2,138`（`100%`）。
  4. **OpenGL-over-Metal 与 Minecraft R11–R16 热路径优化**：打通 `IOAccelSurface` / `IOSurfaceSendRight` Drawable Broker 与 `AppleMetalOpenGLRenderer`，并落地用户态未修改 Managed NoCopy dcache 清理跳过（`96.3%` 跳过率）、范围化 `didModifyRange:` `dc cvac`、64B bindless 切片、`HazardTracker` O(1) 读后读、零拷贝借用 PM4 TLS 发射及 GMEM CSR TLS 修复（根除 R15 早期启动单次 fence hang）。实测 120 Hz 管线天花板达 **`110–115 FPS`**（天际视角，`17,810` 作业 `0 > 16 ms`），稠密森林同视角 `renderDistance=8` 达 **`79.0–83.5 FPS`**（`1524×1016`）与 **`50.0–51.0 FPS`（峰值 `54.5 FPS`，原生 3K，`2.65×`）**；启动及全部 3 轮 `1524×1016`（`48,647` 作业）`0` hang / `0` fault（Run 4 `3k-qos` `slot 173 t=348s` 出现 1 次抢占切换超时无损恢复 `fence=51319`, `guilty=0, failed=0`，全程 `16,220/16,221` 抢占），全部截屏目视无异常。
- 验证结果：构建：通过（`arm64e` release，`CDHash=2fb481e522f2b3671ad80e63346309c82256c3d9`，零 `m2v`/`Turnip`/LLVM 运行时依赖）；单测：通过（`cargo test --workspace` `103/103`、`pm4_a740_test` ASan/UBSan、`run_objc_tests.py` `-Werror` 全过）；实机：通过（Xiaomi Pad 6S Pro `sheng` / 8 GiB / macOS 27.3 `26C5035r`，R1–R16 多轮 RAM `fastboot boot` 实机回归）。
- 证据类型：构建/单测 + 多轮完整实机回归（详见 [../reports/TestTodo.md](../reports/TestTodo.md)）。

---

## 2. `UniXNU/NativeMetal` PR 合并汇总（`feat/a740-bringup`）

> 下表列出 `UniXNU/NativeMetal#1`–`#18` 全部 PR；均已通过双父合并链合入 `feat/a740-bringup`（含 2 笔合入后集成修复，总合入基线 `e27eb323b04fa9c914827677c4e6a0851dbb6392`），随后在其上推送了 `nm01`–`nm04a` 优化提交（`9cc52aeb` / `87877edc`）。

| PR | 范围 / 主题 | PR Head SHA | 进度状态 | 验证结果（构建 / 单测 / 实机） | 证据类型 / 备注 |
| --- | --- | --- | --- | --- | --- |
| [UniXNU/NativeMetal#1](https://github.com/UniXNU/NativeMetal/pull/1) | `fix(pm4,plan)`: Adreno 740 禁用 8 bpp 单平面 UBWC（对齐 Mesa `has_8bpp_ubwc=false`） | `d7806429a7dcddc20d693f6a22a3de5d6b7cd1d9` | 已合并（`e27eb323`） | 构建：通过；单测：通过；实机：通过 | 单轮实机（A8/R8 私有纹理 8/8 通过）；`#11` 内含同类改动 |
| [UniXNU/NativeMetal#2](https://github.com/UniXNU/NativeMetal/pull/2) | `fix(objc)`: 上报 `isFramebufferReadSupported` / `supportsProgrammableBlending` | `2d38833cb73d5602905541c7d364ea36e3f77d04` | 已合并（`e27eb323`） | 构建：通过；单测：通过；实机：通过 | 单轮实机（圆角遮罩恢复圆弧）；已与 `#12` 一并合入 |
| [UniXNU/NativeMetal#3](https://github.com/UniXNU/NativeMetal/pull/3) | `fix(objc)`: `newBufferWithBytesNoCopy:` 支持未页对齐指针与非整页长度 | `3699c2eeb00d70203627d2489e7c7ac07a161743` | 已合并（`e27eb323`） | 构建：通过；单测：通过；实机：通过 | 单轮实机（消除 `iconservicesagent` 270 次 `Could not make MTLBuffer`） |
| [UniXNU/NativeMetal#4](https://github.com/UniXNU/NativeMetal/pull/4) | `fix(objc)`: 未对齐 `constant` 缓冲暂存改为 `-commit` 时复制 | `b65246f1c8471052a1ddbc1d6d30d4d99f143da8` | 已合并（`e27eb323`） | 构建：通过；单测：通过；实机：通过 | 单轮实机（偏移 8 编码后写入通过；>256 KiB 截断见 §3） |
| [UniXNU/NativeMetal#5](https://github.com/UniXNU/NativeMetal/pull/5) | `fix(objc)`: 遵循每次绑定的采样器 LOD 钳制与偏置 | `d1e8a2098468cc390e308ffc8c5b956da1d55e69` | 已合并（`e27eb323`） | 构建：通过；单测：通过；实机：通过 | 单轮实机（`lodMaxClamp:0` 采样正确） |
| [UniXNU/NativeMetal#6](https://github.com/UniXNU/NativeMetal/pull/6) | `feat(objc)`: 支持平铺/UBWC 纹理间子矩形拷贝 | `1d8afae1737f425c0415d8b1880d3729464b28e6` | 已合并（`e27eb323`） | 构建：通过；单测：通过；实机：通过 | 单轮实机（私有 RGBA8 子矩形拷贝 `status 4`） |
| [UniXNU/NativeMetal#7](https://github.com/UniXNU/NativeMetal/pull/7) | `fix(objc)`: 接受含颜色附件但无片元函数的渲染管线 | `5ea415d1303c20bfeaac8c405bb8759304f16a22` | 已合并（`e27eb323`） | 构建：通过；单测：通过；实机：通过 | 单轮实机（RenderBox 前置检查失败 369 → 0，功能已由 `#11` 覆盖并以等价树合入） |
| [UniXNU/NativeMetal#8](https://github.com/UniXNU/NativeMetal/pull/8) | `fix(objc)`: 失败的命令缓冲区仍触发已编码事件 | `0db204507271129cd337ec027396389c3929a89f` | 已合并（`e27eb323`） | 构建：通过；单测：通过；实机：通过 | 单轮实机（防止事件等待方永久挂起） |
| [UniXNU/NativeMetal#9](https://github.com/UniXNU/NativeMetal/pull/9) | `feat(objc)`: 实现 Metal 3 动态顶点属性步长（`MTLBufferLayoutStrideDynamic`） | `57654319aaa1e93a6f4023206b881dcb2828dd59` | 已合并（`e27eb323`） | 构建：通过；单测：通过；实机：通过 | 单轮实机（动态步长三角形渲染通过） |
| [UniXNU/NativeMetal#10](https://github.com/UniXNU/NativeMetal/pull/10) | `perf`: 降低 Metal 前端、Bindless 与 PM4 提交 CPU 开销（社区提交） | `769191127f984b708f9de9f536e2451e12d664d2` | 已合并（`e27eb323`） | 构建：通过；单测：通过；A740 实机：随 `nm01`–`nm04a` 验证通过 | 芯片无关核心优化；A740 120 Hz 实测见 [NATIVE_METAL_BRINGUP_REPORT_2026-11-30.md](NATIVE_METAL_BRINGUP_REPORT_2026-11-30.md) |
| [UniXNU/NativeMetal#11](https://github.com/UniXNU/NativeMetal/pull/11) | `feat`: Adreno 750 支持、16 槽顶点输入、scoped submit、跨进程 `MTLSharedEvent` 等（社区提交） | `768806b1c9022f9c8824b14f3ab8a51a9ba997ef` | 已合并（`e27eb323`） | 构建：通过；单测：通过；A740 实机：随 `nm01`–`nm04a` 验证通过 | 叠在 `#10` 上；与 `#1`、`#7`、`#13`、`#16` 已统一冲突合入 |
| [UniXNU/NativeMetal#12](https://github.com/UniXNU/NativeMetal/pull/12) | `fix(pm4,plan)`: 帧缓冲读取自反馈 pass 设 `FLUSH_PER_OVERLAP_AND_OVERWRITE` | `f90e39359e34d3483c53b0a26ffa5fc847fdf8f7` | 已合并（`e27eb323`） | 构建：通过；单测：通过（PM4 ASan + `metal-plan` 20/20）；实机：通过 | 单轮实机（32 重叠三角形全像素 32/255）；`#2` 必需配套 |
| [UniXNU/NativeMetal#13](https://github.com/UniXNU/NativeMetal/pull/13) | `fix(pm4,plan,ffi)`: 未 16×4 对齐线性 MSAA 解析目标走 `store_cp_blit` 留 GMEM + 拒绝原因诊断 | `b044711c75039c496cfdcb41f62c6cf01a7c16bb` | 已合并（`e27eb323`） | 构建：通过；单测：通过（PM4 ASan + `metal-plan` 22/22）；实机：通过 | 单轮实机（`300×150` IOSurface 4× MSAA 清除 `status 4`）；`#11` 含同类改动 |
| [UniXNU/NativeMetal#14](https://github.com/UniXNU/NativeMetal/pull/14) | `fix(pm4,plan)`: 动态计算 A740 guardband + 对齐 `A8_UNORM` Sysmem A2D 清除到 DW3 | `bd5dde33b655570628514f71ccb48312ff6becc0` | 已合并（`e27eb323`） | 构建：通过；单测：通过（PM4 ASan + `metal-plan` 21/21）；实机：通过 | 单轮实机（桌面回归 + A8 掩码验证通过） |
| [UniXNU/NativeMetal#15](https://github.com/UniXNU/NativeMetal/pull/15) | `fix(air-to-nir)`: 大/不定长 `constant` 缓冲转只读 SSBO、支持 `fmedian3`、扩展指针预分析（v10） | `5f3fa7fac082074b858f2cc23fda06f86e484011` | 已合并（`e27eb323`） | 构建：通过（`-Werror`）；单测：通过（实 Mesa ASan 17/17）；实机：通过 | 单轮实机（桌面、CoreImage、Safari 回归通过） |
| [UniXNU/NativeMetal#16](https://github.com/UniXNU/NativeMetal/pull/16) | `fix(pm4,objc)`: `VFD_DEST_CNTL.WRITEMASK` 按着色器输入 `compmask` 编程 | `59acfdd83953a67974aa3debd75c4b6fda0969e6` | 已合并（`e27eb323`） | 构建：通过；单测：通过（PM4 ASan + ObjC 0 错）；实机：通过 | 单轮实机（根治 Safari/Music/音量 HUD/控制中心全屏斜线与缺失图标）；`#11` 含同类改动 |
| [UniXNU/NativeMetal#17](https://github.com/UniXNU/NativeMetal/pull/17) | `feat(air-to-nir,objc)`: 支持 `air.get_num_samples.i32/i16` 并按采样数（1/2/4）特化编译 | `57adcf19181a8220e1645005c5535bf11c4bdded` | 已合并（`e27eb323`） | 构建：通过（`-Werror`）；单测：通过（实 Mesa ASan 14/14 + ObjC 0 错）；实机：通过 | 单轮实机（`1/2/4` 读回精确，WebKit `ANGLE: ERR` 清零） |
| [UniXNU/NativeMetal#18](https://github.com/UniXNU/NativeMetal/pull/18) | `fix(objc,plan,ffi)`: 自有线性 RT 高度 4 行补齐、延迟 `set*StoreAction:` 与只读缓存回退 | `9007a2d34889ae4739c334531390a10aeb481682` | 已合并（`e27eb323`） | 构建：通过；单测：通过（`metal-plan` 23/23 + ObjC 0 错）；实机：通过 | 单轮实机（桌面回归通过） |
| [UniXNU/NativeMetal#61](https://github.com/UniXNU/NativeMetal/pull/61) | `feat(air-to-nir)`: 编译器整合 PR（1/3）——兄弟 MTLB 可见函数、SCCP FC 剪枝、FC manifest 预编译、资源数组、只读 SSBO 重排、AIR 元数据反射 C-ABI、局部间接数组降 SSA（0 `a0.x`）与 CS `max_waves`/`has_barrier` 反射（替代已关闭 `#32`/`#40`–`#44` 及 `#53` 编译器侧） | `6ec93ca5af58fd18aaeef7e60c272302fb0b498c` | 待合并 | 构建：通过；单测：通过（真实 Mesa `test_air_v6_unit` ASan/UBSan 27/27）；实机：3-PR 集成驱动通过（本分支未单独上机） | 完全独立于 `feat/a740-bringup`，与 `#62` 零文件重叠；`VTMTSComputeFunction` 0 坏点，`fetch_blend_heavy` 11.0 → 3.85 ms |
| [UniXNU/NativeMetal#62](https://github.com/UniXNU/NativeMetal/pull/62) | `feat(pm4,plan,rust)`: 核心引擎整合 PR（2/3）——管线绑定清 `last_pf_valid`、IB1 段尾清缓存/模板守卫/`SP_CS_NDRANGE_7`、4:2:2 raw 16-bit blit、桌面 BC1–BC7 + 非整块上传、单层 UBWC 跨距、owned 池重初始化、sRGB/NaN 清屏、`SB6_FS_TEX` 顺序、16 位格式、GMEM 裁剪/精确写回/1-draw SYSMEM/索引优化、Plan Arena、Method 21、emit 失败转储回放与增量 FFI（替代已关闭 `#20`/`#26`/`#29`/`#31`/`#33`–`#39`/`#59`/`#60` 及 `#21`/`#28`/`#45` Rust/FFI 侧） | `8a5da71fb02ab5ddc2cab6b4ff3271fc8a20981f` | 待合并 | 构建：通过（`arm64e -O3 -fno-exceptions -Werror` + 上游 `.mm` 语法兼容）；单测：通过（`verify_schemas`、`pm4_a740_test` + `compiler_shim_test` ASan/UBSan、Rust 92/92 `-D warnings`）；实机：3-PR 集成驱动通过（本分支未单独上机） | 完全独立于 `feat/a740-bringup`，与 `#61` 零文件重叠；BC1–BC7 枚举对齐 `#19`/`#30`；配套内核 PR [UniXNU/Adreno740#33](https://github.com/UniXNU/Adreno740/pull/33) |
| [UniXNU/NativeMetal#63](https://github.com/UniXNU/NativeMetal/pull/63) | `feat(objc,tests,tools)`: ObjC++ 运行时整合 PR（3/3）——主机测试框架 `run_objc_tests.py`（支持 mock-AIR 与真实 Mesa）、macOS 27 选择器与统一日志、链接/预载库与特化缓存、共享纹理句柄、反射驱动 bindless 切片与管线反射、CoreImage request 5、专用编译锁/QoS/WindowServer 实时线程、非整组 `dispatchThreads:`/根 BO 跟踪、BC1–BC7 + 非整块上传、GPU 时间戳与 `tools/nm-gpubench`（替代已关闭 `#22`–`#25`/`#27`/`#46`–`#52`/`#54`–`#58` 及 `#21`/`#28`/`#45`/`#53` ObjC 侧） | `f3ee25430be1c79b3307ff1e874ab0ca44a5b78e` | 待合并 | 构建：通过；单测：通过（`run_objc_tests.py` mock-AIR 29/29 + 真实 Mesa 30/30）；实机：通过（本树零字节差异驱动实机全项验收） | 线性叠放于 `#61` + `#62` 之上（建议先合 `#61`/`#62` 再变基）；Photos 网格/原图、活动监视器小图标、App Store、台前调度全部正常 |
| [UniXNU/Adreno740#33](https://github.com/UniXNU/Adreno740/pull/33) | `feat(abi,submit)`: Method 21 可变长提交清单（内核侧；附 `NativeAdrenoClient::open` 能力位修复） | `2e63cfe8074b56324c7037fb24a935b8058b50e5` | 待合并 | 构建：主机 ASan/UBSan 测试通过，内核态 `build-arm-driver.py` 未跑；实机：同线上格式的下游内核 + `#62` 全部提交走 Method 21 | 主机测试 + 单轮实机（下游内核） |

> 注：此前逐项拆分的 `UniXNU/NativeMetal#20`–`#29` 与 `#31`–`#60`（共 40 个 PR）已于 2026-12-02 统一关闭，由上述 `#61`–`#63` 完整替代并附带四项新增实机根因修复。

### 暂缓提交上游的本地基础改动（待与 `#10` / `#11` 合入后再对齐重放）

- **macOS 27 选择器补全 + 桌面像素格式扩展 + hangcheck 保持活 VM + CoreImage SPI 拼接门控**：其中可恢复 hangcheck 保持 SMMU VA 代次、扩展桌面像素格式、CoreImage DAG 拼接与 `os_unfair_lock` 锁替换在 `#10` / `#11` 中已有大面积交叉实现。待 `#10` / `#11` 结论明确后再做增量 diff 补提，避免制造大面积合并冲突。

---

## 3. 已确认负结果与系统边界（防重复排查）

1. **Adreno 740 不支持 8 bpp 单平面 UBWC**：
   - 基线：`UniXNU/NativeMetal` `ed1ac63e`；`sheng` Adreno 740，macOS 27.3 `26C5035r`。
   - 观测：私有 `A8Unorm`/`R8Unorm` 启用 UBWC 后采样全 0，且同命令缓冲区内会污染后续线性 R8 采样；锁版本 Mesa `85fda3b36405` 中 A740 `has_8bpp_ubwc = false`。
   - 边界：8 bpp 单平面格式固定走线性/TILE6_3，不进 UBWC（见 `#1`）。
2. **CoreAnimation 满屏斜线与缺失图标的根因是 VFD `WRITEMASK`，而非光栅序或动态步长**：
   - 基线：`#1`–`#9`、`#12` 已合入的本地集成构建；`sheng` Adreno 740。
   - 观测：仅修自重叠光栅序（`#12`）或动态步长（`#9`）均不能消除斜线；`MTLVertexFormatFloat2 -> float4 [[attribute(0)]]` 实测读回 `.z = 38.8428, .w = 0.2803`（SP 寄存器残留），系 `VFD_DEST_CNTL_INSTR.WRITEMASK` 被截断为格式宽度 `0x3` 导致 VFD 默认 `(0, 0, 1)` 写入被掩蔽。按 `compmask` 编程后彻底消除（见 `#16`）。
3. **未对齐 `constant` 缓冲暂存 > 256 KiB 限制**：
   - `#4` 将未对齐 `constant` 缓冲暂存推迟到 `-commit` 时复制，解决了编码后写入丢失，但受 256 KiB 数据块限制，读取 320,000 B 偏移仍会截断；需在后续改为按余数绑定替代大拷贝（见 §4 P2）。
4. **Photos 网格缩略图饱和花屏与活动监视器小图标异常的根因是 PM4 `last_pf_valid` 漏清（非 BC7 解码或 ir3 调度）**：
   - 基线：`UniXNU/NativeMetal` `87877edc`（`nm03` `7d113aa` 引入 `last_pf_valid` 缓存）；`sheng` Adreno 740，macOS 27.3 `26C5035r`。
   - 观测：单 PSO 采样 4080×240 BC7 图集与 Apple Silicon 位级一致（0/61200 块差），`NM_DISABLE_SDS`/`NM_V2_DISABLE_GMEM_IB2`/`IR3_SHADER_DEBUG=nodescprefetch` 全无效果；同渲染通道切换共享相同 32 B `_fsPrefetch` 的两条管线（`pso_plain -> pso_bc7`）必现 34/34 饱和 `{0, 255}` 坏精灵，插入 `count=2` 桥接绘制打断 `memcmp == 0` 后即降为 0/17。根因是 `emit_render_pipeline_state[_dynamic]` 内联写 `SP_PS_INITIAL_TEX_LOAD_CNTL(.count = 0)` 后 `NM_CMD_BIND_RENDER_PIPELINE` 未清 `pstate.last_pf_valid`（已在 `#62` 修复）。
5. **Adreno 740 `MERGEDREGS` 下间接局部 GPR 数组（`r<a0.x + K>` → `hr`）+4 周期延迟冒险**：
   - 基线：`UniXNU/NativeMetal` `87877edc` + 锁版本 Mesa `85fda3b36405`；`sheng` Adreno 740。
   - 观测：VideoToolbox `VTMTSComputeFunction` 的局部 `uint[32]` 间接索引生成 `mov.u32u32 r_full, r<a0.x + K>` 后隔 4 周期读半寄存器 `hr`，导致 HEIF 解码按像素列规律错乱为品红/绿点行。前端开启 `force_indirect_unrolling |= nir_var_function_temp` + 兜底 if-else 降级消除 `a0.x` 后彻底根治（见 `#61`）。
6. **已证伪/非 GPU 根因（无需在图形驱动侧排查）**：
   - **AVIF 图片空白**：ImageIO 报 `AVIF initImage failed err=-39`（CPU / VideoToolbox 侧解码失败，非 Metal 驱动）。
   - **WindowServer 色彩矩阵报错**：`Failed to set ICC matrix/curve 0xE00002C7` 为显示色彩管理层，非 Metal 驱动。
   - **Music 播放无声**：旧版 Python sidecar `MusicKit.js` 报 `CONTENT_EQUIVALENT`，并非音频或 GPU 问题；切换 `UniXNU` `main`（`5659aef`，进程内 C++ EME 引擎）后已解除旧 sidecar 依赖。
   - **宿主机导入仅首次提交清缓存假设 / 三角带 `[[flat]]` 提供顶点假设 / IOSurface 读写后 CPU 改写污染假设**：均已在 `sheng` 上对照 Apple Silicon 实测证伪（全部 0 错）。

---

## 4. `NativeMetal` 性能优化与后续 TODO（Phase 5 / Phase 6）

> 已结合 [README.md](README.md) §4、 [M2V_REFERENCE_BASELINE.md](M2V_REFERENCE_BASELINE.md) 及社区 PR `#10` / `#11` 去重排序。每项优化落地须按 `CONTRIBUTING.md §4` 在 `sheng` 上以 `gpu-dcvs-min=8`（680 MHz）做交错 A/B 并输出显示端 `CTL_FLUSH` FPS、P50/P95/P99 与 Wired 内存对比。

### P0：120 Hz 量化基线建立与前端 CPU 提交税压降

- [x] **PERF-1（合入并实机验证 `UniXNU/NativeMetal#10` 及 `nm01`–`nm04a` 前端/PM4 压降）**
  - 进度状态：已完成（`#10` 已随 `e27eb323` 合入；后续在 `nm01`–`nm04a` 追加 IB2 抽离、`OPT-NM1` GMEM `[[color(0)]]`、不可变 PSO `CP_SET_DRAW_STATE`、`PERF-2` 4 MiB PM4 Ring Arena、不可变 RO 导入与 Draw Bundle FFI，已推送至 `9cc52aeb` / `87877edc`）
  - 实机结果：在 `sheng`（`gpu-dcvs-min=8`、`3048×2032 @ 120 Hz`）`nm04a` 实测 `obs5_blur_chain_3k_window` `119.36 fps`（`P50 8.32 / P99 9.07 ms`，`0%` dup），`obs5_fetch_blend_heavy` `2.474–2.502 ms`（P99 快于 `m2v` `2.35×`），Wired `1,207–1,617 MiB`、BO 峰值 `426 MiB`；完整数据见 [NATIVE_METAL_BRINGUP_REPORT_2026-11-30.md](NATIVE_METAL_BRINGUP_REPORT_2026-11-30.md)。
- [x] **PERF-2（建立 `NativeMetal` 120 Hz 实机量化基线）**
  - 进度状态：已完成（已完成 `nm01`–`nm04a` 四轮 360 s `bot-debug` / `P1DISP01` / `Obs5Bench` 串联基线，见 [NATIVE_METAL_BRINGUP_REPORT_2026-11-30.md](NATIVE_METAL_BRINGUP_REPORT_2026-11-30.md) 与 [reviews/NM04A_FINAL_AUDIT.md](reviews/NM04A_FINAL_AUDIT.md)；剩余 3 项桌面交互场景待 `nm04b` `OPT-NM2` A740 HW VSC 分箱收敛，人工真机应用复验待执行）

### P1：着色器冷启动编译延迟与内核提交/同步税

- [x] **PERF-3（扩大离线预编译 AIR 种子库与跨进程共享缓存）**
  - 进度状态：已完成（`v25` 离线单包 `air-cache-v25.nmpack` 已扩展至 `9,669` 条 `.nmir3` / `48.16 MiB`，配合 `air_cache.cpp` `376 KiB` 索引 + `pread()` 零进程复制；`sheng` 实机 `195/195` 预编译硬门禁通过并落盘 `62,428` 条系统共享缓存，R14 / R16 跨重启 `+0` 新增 `.nmir3` 落盘，见 [../reports/TestTodo.md](../reports/TestTodo.md) §3）
- [ ] **PERF-4（拆解全局着色器编译锁）**
  - 进度状态：待处理
  - 内容：排查并细化 `air-to-nir` / IR3 编译路径的全局互斥锁，避免多管线并行创建时串行阻塞主线程或 `WebKit.GPU`。
- [x] **PERF-5（采用可变长/作用域提交 ABI 与缩短 `commit` 持锁）**
  - 进度状态：已完成（`Method 21` 可变长提交清单已在 `Adreno740` + `NativeMetal@b264bf8` 全面启用，配合 R14–R16 单锁计算批提交、每 CB 本地 Arena、零拷贝借用 PM4 TLS 发射与范围化 `dc cvac`，R16 实机 `Method 21` 达 `175 us/submit`、`5,744` 次 `0` 失败，见 [../reports/TestTodo.md](../reports/TestTodo.md) §4–§5）
- [ ] **PERF-6（跨进程 `MTLSharedEvent` 与超时等待语义）**
  - 进度状态：待处理
  - 内容：合入 `#11` 的 `IOSurfaceSharedEvent` 跨进程句柄支撑，并补全 `encodeWaitForEvent:value:timeout:` 超时处理，消除跨进程同步退化与 Safari/WebKit GPU 等待卡顿。

### P2：GPU 端 GMEM / UBWC / Pass Fusion / FP16 与内存长稳

- [ ] **PERF-7（GMEM 收尾屏障顺序与冗余 Resolve / Cache Maintenance 清理）**
  - 进度状态：待处理
  - 内容：审计 GMEM 收尾阶段 `CACHE_INVALIDATE7` 与 `CP_WAIT_MEM_WRITES` 的发射顺序，消除非必要 resolve 与多余 `CACHE_CLEAN` / `CP_WAIT_FOR_IDLE`。
- [ ] **PERF-8（Liquid Glass / QuartzCore GMEM 成本模型与合法 Pass Fusion 调优）**
  - 进度状态：待处理
  - 内容：针对 `3048×2032` 多层模糊链（`backdrop-filter`、窗口圆角阴影、桌面合成）调优 GMEM tile 成本模型与跨 pass 融合条件，对标 `m2v` `obs5_blur_chain_offscreen` `P50 2.26 ms`。
- [ ] **PERF-9（≥16 bpp 私有渲染目标 UBWC 写/采样闭环验证）**
  - 进度状态：待处理
  - 内容：在保持 8 bpp 禁用 UBWC（`#1`）前提下，核验 `BGRA8` / `RGBA16F` 等 ≥16 bpp 私有 RT 的 UBWC 压缩写入与采样带宽收益（硬件上限：Private 相对 Linear 快 `4.2×–7.1×`）。
- [ ] **PERF-10（Milestone 0B：排查 Adreno 740 FP16 吞吐未翻倍）**
  - 进度状态：待处理
  - 内容：定位硬件基线中 `alu_fp16_fma`（`746 GFLOPS`）未相对 `alu_fp32_fma`（`743 GFLOPS`）翻倍的根因（核查 `air-to-nir` fp16 类型保留、IR3 半精度打包与 OPP 频点）。
- [ ] **PERF-11（`constant` 缓冲余数绑定、16 槽顶点输入与协议补齐）**
  - 进度状态：待处理
  - 内容：以余数绑定替代未对齐 `constant` 缓冲暂存（解除 256 KiB 截断与额外拷贝 BO）；合入 `#11` 的 16 槽顶点输入（满足 ANGLE 需求）；评估并补齐遮挡查询与三次插值过滤。
- [ ] **PERF-12（内存压力治理与 Phase 6 长稳验收）**
  - 进度状态：待处理
  - 内容：完善 BO 池、Staging 与 IOSurface 导入 LRU 在内存压力下的主动裁剪；在 `sheng` 上完成 Phase 6 验收（空闲 10 min `wired ≤ +128 MiB`、100 次应用开关 `≤ +256 MiB`、2 小时混压、100 次 GPU reset 注入恢复、WebGL/WebGPU 与 H.264/HEVC/P010 视频播放）。
