# `sheng` Minecraft 100–120 FPS Full-Stack Optimization & R1–R12 Verification Report

> **Language**: [简体中文](../../reports/SHENG_MC120_OPTIMIZATION_REPORT.md) | English

- **Progress status**: Pending upstream (Hardware-verified locally)
- **Verification results**: Build: Pass; Unit Tests: Pass (host ASan/UBSan + `Adreno740` 8/8 unit tests + `NativeMetal` Rust unit tests + `porting-record.py check`); Hardware: Pass (R1–R12 full on-device regression via RAM `fastboot boot` and read-only TWRP log harvest; UFS never flashed)
- **Evidence type**: Cross-repo source review + Build/Unit tests + R1–R12 full on-device regressions and same-boot A/B comparisons
- **Target platform**: Xiaomi Pad 6S Pro (`sheng`, SM8550-AB: `cpu0–2` `3×A510` on `VDD_APC0`; `cpu3–4` `2×A715` + `cpu5–6` `2×A710` + `cpu7` `1×Cortex-X3` sharing `VDD_APC1`; Adreno 740 `0x43050a01`; 8 GiB LPDDR5X; `3048×2032 @ 120 Hz`), macOS 27.3 `26C5035r` / XNU 12377
- **Benchmark workload**: Minecraft `1.21.4-fabric-perf` (Fabric + Sodium 0.6.13 + Lithium, fixed `ShengBenchWorld` dense forest, `renderDistance=8`, `enableVsync=false`, clean desktop with Stage Manager OFF and Activity Monitor closed):
  - Static `1524×1016` Retina (logical `762×508`, cold start and warm soak);
  - Static native 3K `3048×2032` (logical `1524×1016`);
  - Authentic rendered dense-forest `5.6 m/s` dynamic sprint-pan (`0.28 blocks/tick = 5.60 m/s` matching vanilla sprint speed, `±25°` yaw sweep, `Y=92`, `pitch=0`, traversing ~`330–351` blocks / `20.4–21.9` chunks per run; both early and late screenshots visually verified as 100% rendered dense forest with zero unloaded void).
- **Related documents**: Architecture roadmap in [SHENG_120FPS_ROADMAP.md](../native-metal/SHENG_120FPS_ROADMAP.md), R1–R16 historical baselines in [TestTodo.md](TestTodo.md), active boot-args in [GPU_BOOT_ARGS_REFERENCE.md](../m2v/GPU_BOOT_ARGS_REFERENCE.md).

---

## 1. Final Locally Verified Commits (4 Repositories, Pending Upstream)

All four repositories are built on top of upstream `main` (with local merges of `UniXNU/UniXNU-sheng` PR #171 and `UniXNU/NativeMetal` PR #69), validated end-to-end on hardware in the R12 final release candidate, with clean working trees and zero remote pushes:

| Repository | Final Local Commit SHA (Full 40-char) | Status | Key Scope |
| --- | --- | --- | --- |
| `UniXNU/UniXNU-sheng` | `98278fe09f5ed0dcd43d87d0dbd2295a09fe95d9` | Hardware-verified locally / Pending upstream | ACK/mainline-aligned per-domain thermal policy (`ThermalPolicy.h`), preserved PR #171 multi-source `ThermalLevel`, `CpuFreqProbe.cpp` Method 21 tracking and `d0`/`d1` efficiency-knee capping, `GpuPowerProbe.cpp` lock removal and thermal ceiling, `sheng-edge-prime-cpu.patch` Prime X3 reservation and default CLPC WFI `0xBFu` parking, ASan/UBSan host test suites |
| `UniXNU/NativeMetal` | `1d87a67c4b7fa12ec9bb98e7e7754e583a7fa936` | Hardware-verified locally / Pending upstream | Non-compositor client IOSurface WB-IS coherent imports, WC uncached import probe skipping `dc cvac`, inline OpenGL queue commits, per-queue OQ scratch free-list, 64-slot `ro_cache` & 16-slot `domain_cache`, selective descriptor zeroing and lazy CB collection init |
| `UniXNU/Adreno740` | `a7bcaaaeb4b3b303305f04f02392b447d12acd0e` | Hardware-verified locally / Pending upstream | Exported `native_adreno_submit_count()` and GPU render scheduler hook, default `gpu-impw-seed-skip=2`, `1.2 ms` Ring 1 min slice preventing preemption ping-pong, opt-in WB-IS client imports and `RequireUncached` probe, two-phase unlocked `WorkComplete` retire with cross-VM alias exclusion |
| `UniXNU/UniXNU` | `7d34bf1f109df9811a1a2bbe498d731b01f2f966` | Hardware-verified locally / Pending upstream | Component pin updates for the above `UniXNU/Adreno740` commit |

---

## 2. R16 Baseline → R1–R12 Measured On-Device Progression

All FPS values are authoritative display-side `GopFramebuffer` `[mfb c2]` confirmed flips (cross-checked against `WindowServer` commit cadence). Every static and R9–R12 dynamic screenshot was visually inspected with zero rendering corruption, artifacts, or unloaded void.

| Round | Primary Changes | Static `1524` Cold (FPS avg / peak) | Static `1524` Warm (FPS avg / peak) | Static 3K `3048×2032` (FPS avg / peak) | Dynamic `5.6 m/s` Forest (FPS 32s avg / settled / peak) | Key Findings & Takeaways |
| --- | --- | --- | --- | --- | --- | --- |
| **R16 Baseline** | Upstream baseline (`over_any` 75%/50% global cliff, `displayBound→680 MHz`, missing Method 21) | `79–83` (`qos`/`qos2`) | `79–83` | `50–51` / `54.5` (R15 forest) | Not run | `d1/d2` cut to 50% while `d0` burned 2016 MHz; `publish` `172.4 µs/sub`; 16k+ preempt switches |
| **R1** | ACK per-domain thermal + E-first shedding + GPU lock removal + Method 21 + `impw-seed-skip=2` + Ring 1 `1.2 ms` slice | `74.5` (tail `79.5 / 81.0`) | Not run separately | `58.2–59.5` (sky pitch) | Not run | `publish` cut ~72× to `2.4 µs/sub`, 0 steady preempts; CPU 7 still lost Render thread (busy dropped to 39–59%) |
| **R2** | `d2` 100% frame floor + OQ scratch reuse + `commitAndWaitUntilSubmitted` stall fix | `71.5–77.0 / 79.5` | Not run separately | `45.0–48.1` (forest) | Not run | `pool_h=0`, Wired `-134 MiB`; `sched_edge` idle steal still smeared Render across Gold (CPU 7 only 40–52%) |
| **R3** | XNU CPU 7 `bound_runq` pinning & anti-steal + inline GL commits | `86.8 / 92.5` | Not run separately | `51.0 / 52.5` | Not run | CPU 7 residency jumped to `978‰` median, 0 submit-worker waits, `+13–15 FPS`; exposed `d2` thermal LMh droop |
| **R4** | `NativeMetal` non-RT completion executor & batched dirty BOs + trial `d1` SW shed `2054 MHz` | Not run separately (warm boot) | `83.8 / 87.5` | `47.4 / 51.5` | Not run | **Key HW negative result**: shared `VDD_APC1` pulled `d1` back to `2592 MHz` whenever `d2=2956`; `[submit]` down to `12.86 µs` |
| **R5** | Non-compositor IOSurface WB-IS coherence (Fix A) + unlocked retire (Fix B) + UT/BG A510 containment | `82.36 / 90.5` | `88.38 / 92.0` | `54.71 / 56.5` | Not run | **`[maint] complete` slashed from `10.5–12.9 GiB` to `0 KiB`**; `100%` GPU jobs `< 8 ms` |
| **R6** | `REQUIRE_UNCACHED` WC probe skipping `dc cvac` + `PrepareScratch` pooling + `d1` LMh cap `2188–2323 MHz` | `93.80 / 95.5` (settled) | `94.00 / 107.0` (settled; first >100) | `56.06 / 58.0` | Not run | `NativeMetal` CPU share halved (`21.4% → 9.4%`); first dense-forest peak above 100 FPS (`107.0`) |
| **R7** | Block phantom multi-Gold `3.19 GHz` rail lift + 64-slot `ro_cache` / 16-slot `domain_cache` + selective desc zeroing | `86.75 / 92.5` (background Activity Monitor) | `91.94 / 94.0` (zero jitter, min `90.0`) | `54.17 / 58.5` | Not run | Zero-jitter full window on clean desktop; 3–4 busy Gold cores still clipped `d2` to `~2686 MHz` (~1 ms/f gap) |
| **R8** | First native XNU CLPC WFI core parking (both A710 parked `0x9Fu`) + `edge-gold-spill-e=1` | `73.19 / 77.5` | `90.50 / 93.0` | `48.27 / 55.0` | Not run | **Negative result root-caused**: `d2` held `2956.8 MHz` 100% (coolest `31.3 °C`), but `WindowServer` preempted CPU 7 and 2×Gold starved |
| **R9** | `sheng_prime_reserved_for_render` steering `WindowServer` to A715 + 1-core A710 park (`0xBFu`) | `93.10` / settled **`101.50`** / `102.5` | `97.43` / settled **`99.92`** (reconfirm **`101.66 / 105.30 / 113.0`**) | `57.08` / settled **`59.83`** / `61.5` | Run B `71.9 / 90.5`; Run C **`89.03 / 94.21 (14s) / 98.5`** | **Static achieved 100–113 FPS**; established authentic `5.6 m/s` dynamic benchmark (discarding invalid `0.85 b/t` void flight); dynamic bottleneck traced to 3 saturated Gold cores pulling `d2` to `2491–2580 MHz` |
| **R10** | Adaptive `0xBFu→0x9Fu` + decoupled `d0` up to `2016 MHz` | `86.94 / 94.0` | `88.90 / 93.5` | **`60.10 / 60.5`** (locked 60) | Run 1 `84.85 / 88.0 / 97.0`; Run 2 `83.41 / 84.77 / 91.5` | **Negative result root-caused**: `d0=2016 MHz` exhausted shared SM8550 package LMh budget, stealing `365–614 MHz` from `d2` and tripping `0x9Fu` during static |
| **R11** | Efficiency-knee `d0` framing cap (`1344 / 1017.6 / 902.4 MHz`) + `0xBFu` primary + `d1` `2054.4 MHz` clip trim + conservative fallback `0x9Fu` | `98.00 / 102.5` | **`101.40 / 104.5`** (0 false `0x9f`) | `59.10 / 61.5` | Run 1 (`0xbf`): **`96.41 / 102.69 (16s) / 112.0`**; Run 2 (`0x9f`): `85.36 / 92.0` | **Definitive same-boot A/B**: `0xbf` broke 100–112 FPS in dynamic movement, while `0x9f` lost `11–17 FPS` under identical load despite +20 MHz higher `d2` |
| **R12 (Final RC)** | Default `edge-gold-lmh-shed=1` switched to fixed Stage-1 `0xBFu` (3 Gold + 1 Prime; `=3` preserved as opt-in adaptive) | `96.60 / 101.5` | `98.00` (pre) / `97.42` (post), peak **`102.5`** | **`59.80 / 61.5`** (`0 >16ms`) | Run 1: **`96.19 / 101.62 (16s) / 115.5`**; Run 2: **`95.72 / 102.81 (16s) / 112.0`** | **All gates met**: `0xbf` on 64/64 active samples across all 5 runs (`0` `0x9f`), both dynamic runs settled `>100 FPS` peaking `112–115.5 FPS`, `0 >8ms` across `41,676` jobs, `0 KiB` maint |

---

## 3. Core Mechanisms (ACK / Linux Mainline Alignment + XNU/GPU Co-Design)

1. **SM8550-AB Dual-Rail & Shared Package Power Governance (`UniXNU-sheng/package/{ThermalPolicy.h,CpuFreqProbe.cpp}`)**:
   - Removed the blanket `over_any` 75%/50% CPU cliff while preserving PR #171 `ThermalLevel` (`108 °C` SoC / `52 °C` battery 3 s `SLEEPING` and `IOPMrootDomain` gating) verbatim, replacing ordinary regulation with ACK-aligned progressive curves (`d1` 98–106 °C, `d2` 100–107 °C, DDR `mem-thermal` 90/85 °C hysteresis with fail-closed stale-snapshot retention).
   - Same-boot A/B proved that despite `d0` (`3×A510`) residing on `VDD_APC0` and `d1+d2` sharing `VDD_APC1`, SM8550 firmware LMh enforces a shared package power budget: pushing `d0` into its `1785–2016 MHz` V²f knee steals `365–614 MHz` directly off `d2`. When active framing or latched `gold_shed` coincides with `d2_busy_pm >= 500`, `sheng_d0_framing_cap_khz()` caps `d0` at its efficiency knee (`≤ 1344 MHz` normal, `≤ 1017.6 MHz` on `d2` clipping or P-LMh, `≤ 902.4 MHz` on severe `< 92%` clipping, bounded by `gEFloorKHz=768 MHz` and sparse-LUT guards).
   - Blocked phantom `3187.2 MHz` `d2` boost requests during multi-Gold framing (preventing unnecessary shared `VDD_APC1` voltage lifts that trigger LMh), and trimmed `d1` one step to `2054.4 MHz` when `gold_shed >= 1` and `d2` clips.
   - Wired `native_adreno_submit_count()` so Method 21 (`SubmitNative`) drives frame-floor tracking while exempting `d0` from the 60% floor.
2. **Native XNU CLPC WFI Core Parking & `3+4+1` Heterogeneous Isolation (`sheng-edge-prime-cpu.patch` + `CpuFreqProbe.cpp`)**:
   - Added an 8-slot lock-free seqlock GPU render lease (250 ms) and `sheng_prime_reserved_for_render` across all 5 XNU selection/preemption/steal sites: keeps `role >= 3` (Minecraft Render) on Prime X3 (CPU 7) while steering `WindowServer` (`role == 2, pri 79`) starvation-free onto `A715` (`cpu3–4`) in parallel instead of preempting CPU 7 ~92×/s.
   - Uses native XNU `sched_perfcontrol_update_recommended_cores()` (invoked only after `armcpu_cpu_init_completed != 0` and outside `gLock`, via WFI derecommendation without ever powering down CPUs), defaulting to **fixed Stage-1 `0xBFu`** (parks `cpu6`, retaining `2×A715 + 1×A710 + 1×X3`), relieving `VDD_APC1` LMh without triggering the `0x9Fu` (2×Gold) chunk-meshing and lock-wait starvation seen in R8/R10/R11.
   - Keeps `UT`/`BG` threads on A510 during active GPU rendering and enables selective `role == 0` P→E overflow (`edge-gold-spill-e=1`).
3. **GPU DCVS, Preemption & Zero-Maintenance `NativeMetal` / `Adreno740` Pipeline**:
   - `GpuPowerProbe.cpp` removes the unconditional `displayBound → 680 MHz` lock and fixed `550 MHz` floor (lowering active default to level 3), enforcing ACK-aligned GPU thermal caps (88/92/96 °C 2 °C hysteresis + PR #171 `TRAPPING`/`SLEEPING`) strictly after floor/touch/wake.
   - `Adreno740` + `NativeMetal` enable opt-in WB-IS RW coherence for non-compositor client IOSurfaces (**strictly excluding `WindowServer`/`backboardd` scanout and `ownerUncached` surfaces**), while `RequireUncached` probes and confirms `ownerUncached` WC uncached imports (including compositor surfaces) to skip redundant CPU `dc cvac`; paired with two-phase unlocked retire, this cuts `10.5–12.9 GiB` per-run `dc civac` maintenance to **`0 KiB`**. Combined with inline OpenGL commits, per-queue OQ scratch free-list, 64-slot `ro_cache` / 16-slot `domain_cache`, selective descriptor zeroing, and a `1.2 ms` Ring 1 min slice, `NativeMetal` CPU overhead halved, kernel submit dropped to `~11.5–12.1 µs/sub`, and `100%` of steady-state GPU jobs finished `< 8 ms`.

---

## 4. Added Boot-Args & Environment Rollback Toggles

All new switches below are tagged **`[Hardware-verified locally / Pending upstream]`** and can roll back to baseline behavior: kernel boot-args take effect on the next boot, and userspace environment toggles are read and cached at process initialization:

### 4.1 Kernel Boot-Args (`UniXNU-sheng` & `Adreno740`)

| Boot-Arg | Status | Default | Rollback | Repository & Site | Purpose |
| --- | --- | --- | --- | --- | --- |
| `cpufreq-thermal-legacy` | `[Hardware-verified locally / Pending upstream]` | `0` | `1` | `UniXNU-sheng` (`package/CpuFreqProbe.cpp`) | Restores legacy `over_any` 75%/50% CPU thermal policy and disables new domain/parking policy |
| `cpufreq-e-shed` | `[Hardware-verified locally / Pending upstream]` | `1` | `0` | `UniXNU-sheng` (`package/CpuFreqProbe.cpp`) | Enables E-first shedding and framing efficiency-knee `d0` caps (`1344/1017.6/902.4 MHz`) |
| `cpufreq-prime-frame-pct` | `[Hardware-verified locally / Pending upstream]` | `100` | `60` | `UniXNU-sheng` (`package/CpuFreqProbe.cpp`) | Non-turbo frame floor percentage for Prime X3 (`d2`) during active framing |
| `cpufreq-d1-lmh-cap` | `[Hardware-verified locally / Pending upstream]` | `2323` (MHz) | `0` | `UniXNU-sheng` (`package/CpuFreqProbe.cpp`) | Multi-Gold load/LMh cooperative `d1` ceiling (`2323/2188.8/2054.4 MHz`) during framing |
| `edge-gold-lmh-shed` | `[Hardware-verified locally / Pending upstream]` | `1` | `0` | `UniXNU-sheng` (`package/CpuFreqProbe.cpp`, `ThermalPolicy.h`) | CLPC WFI parking mode: `1`=fixed Stage-1 `0xBFu` (default), `2`=forced `0x9Fu`, `3`=adaptive `0xBFu↔0x9Fu`, `0`=disabled (`0xFFu`) |
| `cpufreq-d2-shed-turbo` | `[Hardware-verified locally / Pending upstream]` | `0` | `0` | `UniXNU-sheng` (`package/CpuFreqProbe.cpp`) | Opt-in `3187.2 MHz` `d2` turbo when parked and unclipped (off by default) |
| `gpu-dcvs-display-top` | `[Hardware-verified locally / Pending upstream]` | `0` | `1` | `UniXNU-sheng` (`package/GpuPowerProbe.cpp`) | `1` restores legacy unconditional `displayBound → 680 MHz` lock |
| `gpu-dcvs-active-min` | `[Hardware-verified locally / Pending upstream]` | `3` | `6` | `UniXNU-sheng` (`package/GpuPowerProbe.cpp`) | Active GPU DCVS minimum LUT level (legacy hardcoded `6`) |
| `gpu-dcvs-thermal` | `[Hardware-verified locally / Pending upstream]` | `1` | `0` | `UniXNU-sheng` (`package/GpuPowerProbe.cpp`) | Enables ACK-aligned GPU thermal ceiling (88/92/96 °C 2 °C hyst + PR #171 pressure) |
| `gpu-dcvs-span` | `[Hardware-verified locally / Pending upstream]` | `3` | `1` | `UniXNU-sheng` (`package/GpuPowerProbe.cpp`) | GPU DCVS step-down smoothing window (upstream `origin/main` default `1`) |
| `edge-prime-cpu` | `[Hardware-verified locally / Pending upstream]` | `7` | `-1` | `UniXNU-sheng` (`patches/xnu-12377/sheng-edge-prime-cpu.patch`) | Prime CPU ID (enables CPU 7 render lease & `WindowServer` isolation; `-1` disables) |
| `edge-gpu-render-boost` | `[Hardware-verified locally / Pending upstream]` | `1` | `0` | `UniXNU-sheng` (`patches/xnu-12377/sheng-edge-prime-cpu.patch`) | Enables active GPU render `TH_BUCKET_SHARE_FG` interactivity floor and Prime reservation |
| `edge-ep-bg-keep` | `[Hardware-verified locally / Pending upstream]` | `1` | `0` | `UniXNU-sheng` (`patches/xnu-12377/sheng-edge-prime-cpu.patch`) | Keeps `UT`/`BG` threads on A510 during active GPU rendering to protect `VDD_APC1` |
| `edge-gold-spill-e` | `[Hardware-verified locally / Pending upstream]` | `1` | `0` | `UniXNU-sheng` (`patches/xnu-12377/sheng-edge-prime-cpu.patch`) | Allows ordinary `role==0` overflow onto A510 while WFI parking is active and Gold saturates |
| `gpu-impw-seed-skip` | `[Hardware-verified locally / Pending upstream]` | `2` | `0` / `1` | `UniXNU/Adreno740` (`NativeAdrenoVm.cpp`) | Default `2` skips redundant pre-submit `dc cvac` on RO+RW (preserves `WorkComplete` `dc civac`) |
| `gpu-preempt-min-slice-us` | `[Hardware-verified locally / Pending upstream]` | `1200` | `0` | `UniXNU/Adreno740` (`NativeAdrenoSubmit.cpp`) | Ring 1 minimum execution slice (µs, cap 4000; applies only when Ring 0 is idle; `0` reverts on next boot) |
| `gpu-import-rw-coherent` | `[Hardware-verified locally / Pending upstream]` | `1` | `0` | `UniXNU/Adreno740` (`NativeAdrenoUserClient.cpp`) | Permits opt-in WB-IS coherent mapping for non-compositor client imports |

### 4.2 Userspace Environment Toggles (`UniXNU/NativeMetal`)

| Environment Variable | Status | Default | Rollback | Code Area | Purpose |
| --- | --- | --- | --- | --- | --- |
| `NM_V2_COHERENT_CLIENT_IOSURFACE` | `[Hardware-verified locally / Pending upstream]` | Enabled (not `0`/`false`/`off`) | `0` | `rust/backend-xnu-adreno` | Requests WB-IS RW coherent imports for non-compositor client IOSurfaces |
| `NM_V2_SKIP_WC_IMPORT_MAINT` | `[Hardware-verified locally / Pending upstream]` | Enabled (not `0`/`false`/`off`) | `0` | `rust/backend-xnu-adreno` | Probes kernel-verified WC uncached imports to skip redundant CPU `dc cvac` |
| `NM_V2_GL_ASYNC_COMMIT` | `[Hardware-verified locally / Pending upstream]` | Disabled (inline commit) | `1` | `objc/NativeAdrenoMetalV2/NativeAdrenoMetalV2.mm` | `1` restores async background submission for OpenGL client queues |
| `NM_V2_GCD_COMPLETION` | `[Hardware-verified locally / Pending upstream]` | Disabled (non-RT executor) | `1` | `objc/NativeAdrenoMetalV2/NativeAdrenoMetalV2.mm` | `1` restores GCD dispatch for command-buffer completion handlers |
| `NM_V2_ZERO_FULL_DESC_SLICE` | `[Hardware-verified locally / Pending upstream]` | Disabled (selective zeroing) | `1` | `objc/NativeAdrenoMetalV2/NativeAdrenoMetalV2.mm` | `1` restores full descriptor-slice zeroing on every pass |

---

## 5. Safety Invariants & Automated Qualification Summary

1. **Preserved Hardware & Kernel Safety Boundaries (Zero Weakening)**:
   - Seatbelt enforcement, TSENS hard trips, PMIC/battery protections, firmware LMh, and PR #171 `ThermalLevel.{h,cpp}` (`108 °C` SoC / `52 °C` battery 3 s `SLEEPING` trigger and `IOPMrootDomain` gating) remain untouched; `pressure_level >= 3` (`TRAPPING`/`SLEEPING`) immediately cancels WFI parking back to `0xFFu` and enforces emergency CPU/GPU ceilings.
   - `gEFloorKHz >= 768 MHz` and DDR thermal `<= 66%` invariants are enforced monotonically after all boost/framing decisions with sparse-LUT floor guards.
   - Shared TCS 2 retains `AppsSmmuLock` + polling completion; **`RSC_DRV_IRQ_ENABLE` bit 2 is never enabled**.
   - `WindowServer`/`backboardd` scanout and `ownerUncached` surfaces remain strictly non-coherent; cross-VM imported BOs enforce full submission exclusion during unlocked completion maintenance.
   - All on-device runs used RAM-only `fastboot boot` and read-only TWRP log collection; UFS was never flashed.
2. **Host Tests & Full-Boot Hardware Health**:
   - All host ASan/UBSan and unit suites passed: `check-thermal-level-host.py`, `check-thermal-policy-host.py` (incl. 20k concurrent seqlock stress), `check-cpufreq-snapshot-host.py` (all 14 scenarios incl. `e-headroom-policy: 169` and `gold-shed-policy: 144` checks), `porting-record.py check` (18 areas), `Adreno740` 8/8 tests, and `NativeMetal` Rust unit tests.
   - R12 final RC full 566 s 5-run session: `0` panics, `0` SErrors, `0` OODMEM, `0` `gpu_seatbelt_deny`, `0` `ThermalTrap`, `0` `kIOPMOverTemp`, `0` `watchdog`, `0` `guilty`, `0` GPU hangs and `0` display fallbacks (`fb`) across all 5 steady-state Minecraft windows, `swap = 0.0 MiB`, steady battery temperature `33.3 °C`.
