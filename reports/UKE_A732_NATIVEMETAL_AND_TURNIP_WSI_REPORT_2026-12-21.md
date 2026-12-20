# `uke` (SM7675 / Adreno 732) `NativeMetal` 适配与原生 Turnip Vulkan 1.4 直通实机报告 (2026-12-21)

- **进度状态**：`NativeMetal` A732 代码 PR `待合并`（`TongHuaQWQ/NativeMetal:feat/adreno-732-support`）；`TurnipDarwinWSI` 独立组件 `已完成`（`TongHuaQWQ/TurnipDarwinWSI` `main` @ `ffb0cb8`）；DPU9 MPO 硬件叠加层直扫 `设计已完成 / 待内核实施`
- **验证结果**：
  - `NativeMetal` A732 补丁：构建 `通过`（macOS-15 CI）；单测 `通过`（`verify_schemas.py` + `cargo test` + `pm4_a740_test` ASan/UBSan）；实机 `通过`（Xiaomi Pad 7 `uke`，macOS 27.3 `26C5035r` 16 KiB）
  - `TurnipDarwinWSI` v11：构建 `通过`；实机 `通过`（Minecraft 26.3 + Sodium 0.9.3 + Iris 1.12.3 关光影与开光影）；Wine + DXVK `未验证`（已补齐 `VK_MVK_macos_surface` 与标准 ICD 清单）
- **证据类型**：`构建/单测` + `单轮与多轮实机 A/B 对比`
- **适用基线**：
  - 设备：Xiaomi Pad 7 (`uke`)，Qualcomm SM7675 (Snapdragon 7+ Gen 3, Adreno 732 `chip_id=0x43030b00`)，8 GiB RAM
  - 系统：macOS 27.3 (`26C5035r`)，原生 16 KiB CPU 页表 + 4 KiB GPU SMMU，SM7675 DPU 9.x 双管线 + UBWC 4.0 直出
  - 关键 boot-args：`gpu-metal=2 dpu-ubwc=2 dpu-scanout=2 gpu-power=9 gpu-dcvs=1 gpu-preempt=2 cpufreq=4 edge-prime-cpu=7`
  - 关联仓库与提交：
    - `UniXNU/NativeMetal` 基线：`24d15979cf470f90b312c2c5db42f41a80638e0b`
    - `TongHuaQWQ/NativeMetal` PR 分支 `feat/adreno-732-support`：`85e29c2`（A732 bringup）+ `027edfd`（A732 UBWC4-UCHE Coherent Barrier 与 6 项 A740 GMEM/SYSMEM 策略对齐）
    - `TongHuaQWQ/TurnipDarwinWSI`：`main` @ `ffb0cb8`（v11）

---

## 1. `NativeMetal` Adreno 732 (`0x43030b00`) 适配与优化实测

### 1.1 改动范围
1. **A732 硬件参数与初始化**（`85e29c2`）：新增 `NM_ADRENO732_CHIP_ID = 0x43030b00`、`1.5 MiB` GMEM（可用 `0x17A000`，3 CCU，`NM_A732_SYSMEM_COLOR_CCU_OFFSET = 0xC0000`）、A732 静态寄存器（`UCHE_CACHE_WAYS=0`、`TPL1_DBG_ECO_CNTL1=0x00040724`、`RB_DBG_ECO_CNTL=1`）及 `air-to-nir` FD735 映射。
2. **A732 UBWC4-UCHE Coherent Barrier 与 GMEM/SYSMEM 策略补齐**（`027edfd`）：修复 `cpp/pm4-a740/src/emitter.cpp` 中 8 处仅判断 `NM_ADRENO740_CHIP_ID` 而遗漏 `NM_ADRENO732_CHIP_ID` 的分支（`a740_ubwc_uche_ok`、`a740_prefer_sysmem_1x`、`a740_gmem_clear_ubwc`、`a740_zero_draw_linear_multi_tile`、`a740_3d_sysmem_1x`、`fb_persistent_1x_ok`、`a740_linear_mrt_ls_demote`）。

### 1.2 实机收益对比（Xiaomi Pad 7, `3200x2136 @ 120Hz` DPU9 UBWC 4.0）

| 指标 | 旧基线 (`82c2454f + PR#81`) | `24d1597 + A732` (bringup) | `24d1597 + A732 + 027edfd` (UCHE/GMEM 对齐) |
| --- | --- | --- | --- |
| `WindowServer` 桌面空闲 CPU | 未记录 | 未记录 | **`6.2%`** |
| `WindowServer` 3D 负载 CPU（MC 期间） | `~67%` | `44.9% – 61.1%` | **`28.7%`（开光影）/ `57.1%`（110+ fps）** |
| `WindowServer` RSS 内存 | `~297 MiB` | `145 – 187 MiB` | **`118 – 132 MiB`** |
| DPU9 UBWC 4.0 (`kern.unixnu_dpu9_ubwc_diag`) | `errs=0` | `flips=198122 errs=0` | `flips=24237 errs=0` |
| MoltenVK MC 26.3 关光影 FPS (`1600x1068`) | 未记录 | `100–120`（静止 `130`） | 同级（待单独复测） |

---

## 2. 原生 Turnip Vulkan 1.4.354 Darwin WSI 直通 (`TurnipDarwinWSI`)

### 2.1 背景与定位
`NativeMetal` 主线服务于原生 Metal 及 `Wine + D3DMetal` 路径；而原生 Vulkan 游戏/模拟器（如 Minecraft 26.3 + Sodium + Iris）与 `Wine + DXVK` 若走 MoltenVK，会受限于 Metal 描述符/采样器堆上限（Iris 1.12.3 直接抛出 `VulkanSamplerHeap.maximumLayout: device cannot support Iris's frame descriptor heap`）。

`TongHuaQWQ/TurnipDarwinWSI` 提供独立的用户态零拷贝 Darwin WSI 适配层，使 Vulkan 应用直连 Mesa Turnip（`Vulkan 1.4.354 → Turnip/ir3/PM4`），与 `NativeMetal` 互补共存：

- 零拷贝 16 KiB 对齐 `IOSurface` 交换链（`VK_EXT_external_memory_host` + `VK_EXT_image_drm_format_modifier` LINEAR）；
- 完整暴露 `VK_KHR_surface`、`VK_EXT_metal_surface`、`VK_MVK_macos_surface`（兼容旧版 Wine/DXVK）、`VK_KHR_swapchain`、`VK_KHR_get_surface_capabilities2` 及标准 Khronos ICD JSON；
- **`CALayer.contentsOpaque = YES` 零成本消黑边**：通知 `WindowServer` 忽略 `'BGRA'` `IOSurface` 的 alpha 通道，消除应用写出 `alpha=0` 导致的黑地平线/黑太阳问题（保留 `UKE_WSI_GPU_ALPHA=1` 64B-burst Compute Shader 兜底）；
- **120 Hz 尾沿延迟提交（`8.2 ms`）+ 单帧 `condvar` 唤醒 + 虚拟化 Acquire 二值 Semaphore**：严格限制 `WindowServer` `CATransaction` 频率 ≤120/s、消除 4 帧全管线排空卡顿与每帧空 `vkQueueSubmit` IOCTL。

### 2.2 实机性能对比（MC 26.3 + Sodium 0.9.3 + Iris 1.12.3 + Lithium 0.26.3）
测试条件：`1600x1068`，渲染距离 16 / 模拟距离 12，Java 25.0.5.1（`-XX:+UseZGC -XX:+UseCompactObjectHeaders -Xmx3072m`），`TU_DEBUG=noconform`，`TU_AUTOTUNE_FLAGS=preempt_optimize`。

| 后端方案 | 关光影 FPS (`avg` / `p50` / `p99`) | Iris `ComplementaryReimagined_r5.9.3` FPS | GPU 温度 / `WindowServer` CPU |
| --- | --- | --- | --- |
| MoltenVK → `NativeAdrenoMetalV2` | `100–120`（静止 `130`） | ❌ 不支持 (`VulkanSamplerHeap`) | `76.7°C` / `70.2%` |
| Turnip 16K + WSI v8（每帧 Compute alpha-fix） | `74.9–83.0` / `86.7` / `32–46` | `20.8–25.6`（均值 `22.2`） | `68.7°C` / `90.9%` |
| **Turnip 16K + WSI v9/v10/v11（`contentsOpaque` + 120Hz 尾沿 + 虚拟 Sem）** | **`111–138.9` / `146.4` / `56–81.8`** | **`34.2–39.0`（均值 `35.9`，`p99=20–24`）** | **`65.0–68.2°C` / `28.7–57.1%`** |

---

## 3. 负结果与已知边界

1. **MoltenVK + Iris 1.12.3 不可用**：即使启用 `MVK_CONFIG_USE_METAL_ARGUMENT_BUFFERS=1` 与 `NativeMetal` PR `#86` Tier-2 bindless，Iris 仍因 MoltenVK 报告的描述符堆上限不足而报 `IllegalArgumentException: device cannot support Iris's frame descriptor heap`。需原生 Turnip 路径解决。
2. **CPU NEON 每帧修补 `IOSurface` alpha 会导致黑屏闪烁**：即使调用 `sys_dcache_flush`，在异步呈递下与 GPU 写竞争仍会触发偶发黑帧；Fragment RenderPass 修补虽无闪烁但触发 GMEM 3D-load/2D-store 使帧率跌至 ~61 fps；Compute SSBO 恢复至 ~80 fps 但仍有 ~35–55 fps 开销。最终通过 `CALayer.contentsOpaque = YES` 零成本根治。
3. **`TU_DEBUG=noconform,forcecb` 在 Iris 光影下均值小幅回退**：A/B 实测 `forcecb` 将 `p99` 从 `24.3` 提至 `27.7 fps`，但 `avg` 从 `35.9–39.0` 降至 `33.3–34.0 fps`，故默认仅保留 `TU_DEBUG=noconform`。
4. **WSI Swapchain 仍为线性 `IOSurface`**：目前离屏 RT/深度均走 Adreno UBWC 4.0，但最终 Swapchain 仍为 `DRM_FORMAT_MODIFIER_LINEAR`（`1600x1068` 为 `6.8 MB/帧`）。端到端 UBWC 4.0 Swapchain 与 DPU9 硬件叠加层直扫（MPO）留待后续内核协同实现。
5. **SM7675 DPU9 MPO 硬件边界审计**：原厂设备树确认 SM7675 物理上仅有 `2 VIG (VIG0/1) + 5 DMA (DMA0..4)`（少于 SM8550），当前空余 `DMA2/DMA3`（无 QSEED4 缩放器），且 Display SMMUv2 Context Bank 3 已有 `448 MiB` 空闲 IOVA（支持 16 KiB 离散页拆 4×4 KiB 映射）；未来实施 MPO 必须经 `NativeLegacyDisplay::getWorkLoop()` 串行化访问 `CTL0/CTL_FLUSH` 并将硬件光标移至 Stage 5。
