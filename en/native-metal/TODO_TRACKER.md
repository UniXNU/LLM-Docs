# `NativeMetal` (Adreno 740) Desktop Rendering Progress and Performance Optimization Tracker

> **Language**: [简体中文](../../native-metal/TODO_TRACKER.md) | English

- **Last Updated**: 2026-12-04
- **Hardware Safety Limit**: Use only RAM `fastboot boot` and read-only TWRP `dd` on `sheng`; flashing or erasing UFS is strictly prohibited
- **Hardware Baseline**: Xiaomi Pad 6S Pro (`sheng`, 8 / 12 GiB, SM8550-AB, Adreno 740 `chip_id=0x43050a01`, `3048×2032 @ 120 Hz`), macOS 27.3 `26C5035r`
- **Key Boot Args**: `gpu-metal=1 fb-gpu=1 fb-bgra=1 gpu-dcvs=1 gpu-addon=1 gpu-owned-coherent=1 ci-mps=0` (default `gpu_backend = "native"`); see [NATIVE_METAL_BRINGUP_REPORT_2026-11-30.md](NATIVE_METAL_BRINGUP_REPORT_2026-11-30.md) for the 120 Hz benchmark suite
- **Upstream Code Baseline**: `UniXNU/NativeMetal` branch `feat/a740-bringup` (PRs `#1`–`#18` merged at `e27eb323b04fa9c914827677c4e6a0851dbb6392`, followed by rebased `nm01`–`nm04a` commits `9cc52aebfe88761726d0b4e37b3d7eb4735fc74b` and test-tool path cleanup `87877edc491c869bff5288178ee4d6609bce562b`; earlier PR development base `ed1ac63e`), pinned Mesa compiler revision `85fda3b36405bcaea8bffc64aa4f2651dc90770d`
- **References**: [README.md](README.md) (3-tier 120 Hz acceptance bars), [M2V_REFERENCE_BASELINE.md](M2V_REFERENCE_BASELINE.md) (`m2v` measured FPS/latency/memory baseline), [NATIVE_METAL_BRINGUP_REPORT_2026-11-30.md](NATIVE_METAL_BRINGUP_REPORT_2026-11-30.md) (`nm01`–`nm04a` hardware bringup and optimization report)

---

## 1. Current Overall Status

### Desktop Rendering and Core App Correctness Convergence (Phase 3 / Phase 4 Functional Closure)

- Progress status: Merged (all 18 PRs `UniXNU/NativeMetal#1`–`#18` are merged into `feat/a740-bringup` at `e27eb323`, followed by `nm01`–`nm04a` 120 Hz optimization iterations pushed at `87877edc`; a few incremental macOS 27 selector and CoreImage SPI adjustments remain to be aligned as needed)
- Verification results: Build: Passed (macOS 27.3 `arm64e` release driver bundle, `air_cache_entries = 296`, zero `m2v`/`Turnip` runtime dependencies); Unit tests: Passed (per-PR Rust `metal-plan` / `pm4_a740_test` ASan+UBSan / real Mesa `test_air_v6_unit` ASan+UBSan / ObjC++ syntax checks); Hardware: Passed (single-run `sheng` verification)
- Evidence type: Single-run hardware (functional/visual verification + bare Metal / CoreAnimation / CoreImage microtests); see [NATIVE_METAL_BRINGUP_REPORT_2026-11-30.md](NATIVE_METAL_BRINGUP_REPORT_2026-11-30.md) for subsequent 360 s 120 Hz display-side `GopFramebuffer` `CTL_FLUSH` FPS / P50 / P95 / P99 / Wired measurements
- Results:
  - End-to-end desktop rendering clean: translucent menu bar, Dock frosted glass and icons, rounded window corners and shadows, volume HUD, Control Center icons, Music UI, and Safari web pages + CJK address bar show no diagonal artifacts, blank squares, or missing vector glyphs.
  - Hardware microtests passed: `MTLVertexFormatFloat2 -> float4` center pixel readback `(0.062500, -0.062500, 0.000000, 1.000000)` (matching Apple Silicon); native `512×512` `CAShapeLayer` (default and `CA_DISABLE_GENERIC_SHADERS=1`) `inside_blue = 30172/30171`, `outside_nonwhite = 0`; `get_num_samples()` readback `1.000 / 2.000 / 4.000` at `1× / 2× / 4×`; `8 bpp` private texture sampling `8/8` formats passed; `CoreImage` filters `7/7` non-zero; `32` self-overlapping framebuffer-fetch triangles summed to `32/255`; unaligned `300×150` linear `4× MSAA` clear returned `status 4`.
  - System health: `WindowServer` `runs = 1`, driver `runtime-stderr.log` 0 errors, Safari/WebKit unified log `ANGLE: ERR` **0**, `MTLFunctionStitching` / `Metal library creation failed` **0**, zero new `.ips` crashes.
- Next steps: Advance remaining Phase 5/6 items (`nm04b` `OPT-NM2` VSC binning, `PERF-3`–`PERF-12`, and manual real-app verification).

### 2026-12-01: Desktop Regression Fixes and Upstreaming Downstream Work Item by Item (from `#20`)

- Progress status: Pending merge ([UniXNU/NativeMetal#20](https://github.com/UniXNU/NativeMetal/pull/20)–[#29](https://github.com/UniXNU/NativeMetal/pull/29) submitted, see §2; the remaining downstream commits are being split and submitted, small and independent fixes for problems upstream also has first)
- Background: On `sheng`, a downstream branch (based on `ed1ac63e`) lost UI when a Stage Manager window was minimized and restored, and glass layers lost their content. The unified log showed WindowServer dropping hundreds of command buffers per boot with `nm_pm4_a740_emit_batch_inprocess status=-12`. Downstream emit-failure reporting (`file:line` plus dumps of failing batches) let all dumped batches be replayed on the host. Root cause: the SYSMEM framebuffer-fetch path passes the attachment's `array_pitch_bytes = stride × height` to the descriptor packer, which rejected single-layer UBWC views (see `#20`). After the fix, the same device booted with 0 emit failures and 0 command-buffer errors, and Stage Manager and glass layers render correctly.
- Verification: Build: Pass; Unit: per PR (`#20`, `#21` and `#26` add tests that fail before and pass after; ObjC changes are syntax-checked only because upstream has no ObjC test harness); Hardware: the same changes passed downstream, none of the ports onto `feat/a740-bringup` were run on hardware
- Evidence type: Single-run hardware (downstream) + build/unit (ports)
- Comparison measurement (downstream, single-run hardware, not in any code repository):
  - Tool: a self-written `nm-gpubench`. `Obs5Bench` is not public, so the scenarios described in [M2V_REFERENCE_BASELINE.md](M2V_REFERENCE_BASELINE.md) were re-implemented in ObjC++/Metal, with pipelines built ahead of time and one command buffer per iteration. The workloads differ from `Obs5Bench`, so absolute numbers are not comparable with that baseline.
  - Conditions: Xiaomi Pad 6S Pro `sheng`, macOS 27.3 `26C5035r`. Both images share the kernel, Data seed and boot args (including `gpu-owned-coherent=1 vsync-fixed=1 gpu-dcvs-min=8`) and differ only in the GPU user space.
    - NativeMetal: the downstream driver (the `#20` fix plus optional GPU timestamps).
    - m2v: `UniXNU/AdrenoMetal` `main` `a4f768f` + open PRs `#79`–`#84`, and `UniXNU/UniXNU` `main` `4765758` + PRs `#338` and `#346`.
  - Metric: 5 rounds × 60 iterations per stack; the median of the per-round P50. On both stacks, GPU time comes from `CP_ALWAYS_ON_COUNTER` at command-buffer start and end (NativeMetal's optional timestamps; Vulkan timestamps for m2v).

    | Scenario | NativeMetal GPU / wall ms | m2v GPU / wall ms |
    | --- | --- | --- |
    | `pass_fusion_plain_1k` (1K, 4 passes) | 0.150 / 0.319 | 0.256 / 0.497 |
    | `fetch_blend_heavy` (720p, 64 framebuffer-fetch draws) | 11.01 / 11.44 | 11.00 / 11.60 |
    | `blur_chain_offscreen` (3048×2032, 7 passes) | 5.94 / 6.41 | 6.22 / 6.90 |

  - Correctness: NativeMetal passes 7/7 scenarios. m2v fails `fetch_blend_order` (framebuffer-fetch blending with a single self-overlapping draw) with 261,575 / 261,968 covered pixels wrong in every round. This is the same existing difference recorded in [M2V_REFERENCE_BASELINE.md](M2V_REFERENCE_BASELINE.md); this scenario overlaps more deeply. Round-to-round spread is < 2%.
- Next steps: Keep splitting and submitting the remaining downstream work (reflection-bounded bindless slices, `SB6_FS_TEX` ordering, GPU timestamps and the benchmark tool, emit-failure diagnostics, several AIR compiler fixes). BC1–BC7 uses the same values as PR `#19` under different names, so it will be coordinated with `#19` instead.


### 2026-12-01 (cont.): Remaining Downstream Work Ported, Integration-Tested and Submitted (`#31`–`#60`, Adreno740 `#33`)

- Progress status: Pending merge.
  - Every remaining item was re-ported only after confirming that upstream has the same bug or gap. Not submitted: the Mesa init lock (Mesa is already thread-safe), CoreImage stitch constants (not reproducible upstream), bucketed BO cache, scratch reuse, coalesced completion and the MTLCompiler reply cache (negligible gain on upstream or duplicating existing mechanisms). BC1–BC7 overlaps `#19`/`#30` and is not submitted.
  - Cross-PR merge notes are in each PR's "Merge notes": new ivars the function clone must copy, air-to-nir `kRevision` bumps, duplicate test helpers.
- Overlap check before submitting: upstream's new `#30` (A750 AAA bringup) was compared item by item by content. It duplicates none of these; there are only textual conflicts. Its `ACCESS_CAN_REORDER` applies to `load_global`, while `#44` covers SSBO/constant-buffer loads, so the two are complementary.
- Verification:
  - Build: Pass.
  - Unit: Pass. On the integration branch (`feat/a740-bringup` `87877ed` + `#20`–`#60`): `cargo test` 89/0, `pm4_a740_test` ASan/UBSan, ObjC host tests 27/0 (with real Mesa), real-Mesa `test_air_v6_unit` 26/0, and the `arm64e` `-O3 -Werror` build all pass.
  - Hardware: single-run pass with the integration image (the PRs were not tested alone).
- Evidence type: Build/unit + single-run hardware (Xiaomi Pad 6S Pro `sheng`, macOS 27.3 `26C5035r`, integration image).
- Hardware results:
  - The user checked Stage Manager, glass layers, idle and window drag: no regressions. Driver emit failures 0, command-buffer errors 0.
  - `nm-gpubench` 5 rounds × 60 iterations all pass. GPU p50 compared with the downstream driver at the time of `#20`–`#29`:
    - `fetch_blend_heavy` 11.0 → **3.85 ms** (m2v 11.0 ms). Probably mostly from `#44`; not isolated from `#33`.
    - 1K fusion 0.151 ms and 3K blur chain 5.96 ms, unchanged.
  - Shared texture handle round trip succeeds (`#51`); the four 16-bit format clears read back exactly as on an Apple M5 (`#34`).
  - Method 21: 16834 submits, 0 failures (`#60` + a downstream kernel with the same wire format). WindowServer has 8 threads at real-time priority 79R (`#58`).
- Open: Music's icon, re-rendered at a size IconServices had not cached, shows sparse white specks; an Apple GPU render is clean. Whether this series or the base causes it is not bisected yet.

### 2026-12-02: Consolidated 40 PRs into 3 Subsystem PRs (`#61`–`#63`) Plus Four Newly Root-Caused Hardware Fixes

- Progress status: Pending merge ([UniXNU/NativeMetal#61](https://github.com/UniXNU/NativeMetal/pull/61), [#62](https://github.com/UniXNU/NativeMetal/pull/62), [#63](https://github.com/UniXNU/NativeMetal/pull/63), plus companion kernel PR [UniXNU/Adreno740#33](https://github.com/UniXNU/Adreno740/pull/33); the 40 individual PRs `#20`–`#29` and `#31`–`#60` were closed as superseded with direct pointers to reduce review and merge overhead).
- Newly diagnosed and fixed defects (all verified on hardware):
  1. **`GBGR422`/`BGRG422` 4:2:2 texture blit failure (`#62`)**: `emitter.cpp`'s copy format table lacked 4:2:2, failing `copyFromBuffer:...toTexture:` with `UNSUPPORTED_FEATURE`; copy as raw 16-bit `FMT6_8_8_UNORM` A2D/M2M blits matching Turnip's linear 4:2:2 layout.
  2. **`VTMTSComputeFunction` indirect local array `a0.x` register hazard, IB1 close cache cleaning, and unaligned `dispatchThreads:` (`#61` + `#62` + `#63`)**: enable `force_indirect_unrolling |= nir_var_function_temp` + fallback `nir_lower_indirect_derefs_to_if_else_trees` (`0 a0.x`), eliminating alternating magenta/green HEIF decode scanlines; add IB1 segment/batch close `CCU_RESOLVE_CLEAN` + `CACHE_FLUSH7`, stencil-off guard without a stencil plane, `SP_CS_NDRANGE_1/3/5/7` tail-group sizing, root BO tracking, and reflected `max_waves`/`has_barrier` workgroup caps.
  3. **Desktop `BC1–BC7` 14 formats and non-whole-block region uploads (`#62` + `#63`)**: aligned with `#19`/`#30`'s exact enum IDs and names (`130..153`), and relaxed BC `replaceRegion:` / `getBytes:` / blit size checks to require block-aligned origins and level bounds while accepting non-multiple-of-4 region sizes (matching Apple Metal and Photos `4080×240` BC7 thumbnail atlas sprite uploads).
  4. **PM4 `NM_CMD_BIND_RENDER_PIPELINE` missing `pstate.last_pf_valid = false;` (`#62`)**: `emit_render_pipeline_state[_dynamic]` unconditionally emits `SP_PS_INITIAL_TEX_LOAD_CNTL(.count = 0)` inline in SDS and non-SDS paths, but `NM_CMD_BIND_RENDER_PIPELINE` only cleared `last_dbias_valid`. Switching to another pipeline sharing an identical `NmFsPrefetchPayload` (Photos `Tungsten` sprites, `IconRendering` layers) elided `NM_CMD_SET_FS_PREFETCH`, leaving `.count = 0` so the FS read uninitialized SP registers. Clearing `pstate.last_pf_valid` after pipeline emission (preserving identical-PSO elision) fixes all cases.
- Verification:
  - Build: Pass (`arm64e` macOS 27.3 release driver bundle, `objc_sync_imports = 0`, `air_cache_entries = 308`; `#61` zero-Mesa C-ABI, `#62` all `pm4-a740` `arm64e -O3 -fno-exceptions -Werror` + upstream `.mm` syntax compatibility all pass).
  - Unit: Pass (`#61` real Mesa `85fda3b36405` `test_air_v6_unit` ASan/UBSan **27/27 `failures=0`**; `#62` `verify_schemas.py` 4 schemas / 34 structs, `pm4_a740_test` + `compiler_shim_test` + C11 CABI ASan/UBSan, Rust workspace **92/92** `-D warnings` + `host-mock`; `#63` `run_objc_tests.py` mock-AIR **29/29** + real Mesa **30/30**).
  - Hardware: Pass (`#63`'s exact 0-byte-diff driver tree verified on Xiaomi Pad 6S Pro `sheng` / SM8550 / Adreno 740 / macOS 27.3 `26C5035r` via RAM `fastboot boot`).
- Evidence type: Build/unit + single-run hardware (Xiaomi Pad 6S Pro `sheng`, macOS 27.3 `26C5035r`).
- Hardware results:
  - Visual confirmation: `Photos.app` album grid thumbnails (BC7 atlas + multi-PSO sprites) and full originals, Activity Monitor small icons, App Store images, Stage Manager, and glass layers all clean; 0 `Photos` driver errors, 0 GPU / `WindowServer` / `Photos` `.ips` crashes.
  - Hardware probes all green: multi-PSO FS prefetch switch probe (`single_b` / `same_pf_switch` / `via_nopf_switch` / `diff_pf_switch` / `cull_change_same_pso`) **5/5 `bad=0/4096`**; `bc_partial_region` (`120×90` / `90×120` / `121×61`) **3/3 `status=4`**; `bc_sample_quad` **5/5 `0/2280`**; `icon_render` **8/8** (`Music 7`, `Activity Monitor 16`, `Photos 32`, `Safari 13`); `VTPixelTransferSession` 1:1 (30 rounds) + scaled resampling **0 bad pixels**.

### 2026-12-04: `sheng` 8 GiB NativeGPU TestTodo (R1–R16) Closure and OpenGL-over-Metal / Minecraft Optimization

- Progress status: Completed local integration and full hardware verification (local unpushed; `UniXNU/NativeMetal` `feat/a740-bringup` `b264bf8ccf73ffe14d78b48840560445136d9624`, `UniXNU/UniXNU` `main` `816e8d19003b18ecbe725540bd62783030330f19`, `UniXNU/Adreno740` `main` `f85a890caf297b51ea38b83c46a9a0632219a6f1`, `UniXNU/UniXNU-sheng` `main` `d5dc6ea1fd1ad4371317ecbd437c55bccba58e7d`, `UniXNU/uefi-sheng` `sheng` `3dccc855218fff19cf23f80320f5d407f640d623`; detailed per-goal acceptance in [../reports/TestTodo.md](../reports/TestTodo.md)).
- Key landed changes:
  1. **Boot Physical Memory & System Memory Governance**: `hw.memsize` sustained at **`7,699.5 MiB` (`8,073,469,952 B`, `+326.1 MiB`)** across `29` outside ranges with 0 faults; combined with `air_cache.cpp` index + `pread()`, lazy `_airCompiler`, WS IOSurface LRU trimming, and bounded idle compressor, R14–R16 desktop and post-Minecraft steady Total Used Memory stays within **`2.935–3.385 GiB`** (`swap = 0/0`, final Wired `~1.14 GiB`, zero rebound).
  2. **`v25` Precompiled Seed Pack & `195/195` On-Device ShaderCache Hard Gate**: `air-cache-v25.nmpack` packs `9,669` `.nmir3` entries (`48.16 MiB`, `0` crashes); on-device precompile cleared `195/195` (`0` crashes / `0` timeouts, Pass 2 `256/256` `100%` disk reuse); R14 / R16 verified `62,428 → 62,428` (`+0` new `.nmir3` disk writes) across reboots and `en-US → zh-Hans-CN` locale switch.
  3. **Chrome Liquid-Glass & 120 Hz Desktop**: Final R16 `nm-desktop-r16` (Simplified Chinese `zh-Hans-CN` UI) measured `chrome_complex_scroll = 49.97 FPS` (span `50.28 FPS`, `1.48%` dup, `P50 = 16.767 ms`, `drops = 0`, `PASS` — `+14.1%` over `m2v` `43.80 FPS`) with `0` `exit(34)`; `Method 21` dropped to **`175 us/submit`** (`5,744` calls, `0` failures); `[gpu recovery]` `hangs=0, faults=0`; `[gpu preempt]` `2,138/2,138` (`100%`).
  4. **OpenGL-over-Metal & Minecraft R11–R16 Hot-Path Optimization**: Enabled `IOAccelSurface` / `IOSurfaceSendRight` Drawable Broker and `AppleMetalOpenGLRenderer`, plus userspace unmodified Managed NoCopy dcache-clean skip (`96.3%` skip rate), range-scoped `didModifyRange:` `dc cvac`, 64B bindless slices, `HazardTracker` O(1) read-after-read, zero-copy borrowed PM4 TLS emit, and restored GMEM CSR TLS build (eliminating R15 early-boot single fence hang). Verified **`110–115 FPS`** 120 Hz pipeline ceiling (sky-pitch, `17,810` jobs with `0 > 16 ms`) and **`79.0–83.5 FPS`** (`1524×1016`) / **`50.0–51.0 FPS` (`54.5 FPS` peak, Native 3K, `2.65×`)** in dense forest (`renderDistance=8`); `0` hangs / `0` faults across boot + all 3 `1524×1016` runs (`48,647` jobs; Run 4 `3k-qos` `slot 173 t=348s` hit 1 late preempt switch timeout recovered cleanly `fence=51319`, `guilty=0, failed=0`; `16,220/16,221` preempts overall), and all screenshots visually verified clean.
- Verification: Build: Pass (`arm64e` release, `CDHash=2fb481e522f2b3671ad80e63346309c82256c3d9`, zero `m2v`/`Turnip`/LLVM runtime deps); Unit: Pass (`cargo test --workspace` `103/103`, `pm4_a740_test` ASan/UBSan, `run_objc_tests.py` `-Werror` all pass); Hardware: Pass (Xiaomi Pad 6S Pro `sheng` / 8 GiB / macOS 27.3 `26C5035r`, multi-run R1–R16 RAM `fastboot boot` regression).
- Evidence type: Build/unit + multi-run full hardware regression (see [../reports/TestTodo.md](../reports/TestTodo.md)).

---

## 2. `UniXNU/NativeMetal` PR Merge Summary (`feat/a740-bringup`)

> All 18 PRs (`UniXNU/NativeMetal#1`–`#18`) have been merged into `feat/a740-bringup` via a two-parent merge chain (with 2 post-merge integration fixes at `e27eb323b04fa9c914827677c4e6a0851dbb6392`), followed by `nm01`–`nm04a` optimization commits (`9cc52aeb` / `87877edc`).

| PR | Scope / Topic | PR Head SHA | Progress Status | Verification (Build / Unit / Hardware) | Evidence / Notes |
| --- | --- | --- | --- | --- | --- |
| [UniXNU/NativeMetal#1](https://github.com/UniXNU/NativeMetal/pull/1) | `fix(pm4,plan)`: Disable 8 bpp single-plane UBWC on Adreno 740 (matching Mesa `has_8bpp_ubwc=false`) | `d7806429a7dcddc20d693f6a22a3de5d6b7cd1d9` | Merged (`e27eb323`) | Build: Pass; Unit: Pass; Hardware: Pass | Single-run hardware (A8/R8 private textures 8/8 passed); `#11` included matching prod change |
| [UniXNU/NativeMetal#2](https://github.com/UniXNU/NativeMetal/pull/2) | `fix(objc)`: Advertise `isFramebufferReadSupported` / `supportsProgrammableBlending` | `2d38833cb73d5602905541c7d364ea36e3f77d04` | Merged (`e27eb323`) | Build: Pass; Unit: Pass; Hardware: Pass | Single-run hardware (rounded corner masks restored); merged together with `#12` |
| [UniXNU/NativeMetal#3](https://github.com/UniXNU/NativeMetal/pull/3) | `fix(objc)`: Accept unaligned pointers and lengths in `newBufferWithBytesNoCopy:` | `3699c2eeb00d70203627d2489e7c7ac07a161743` | Merged (`e27eb323`) | Build: Pass; Unit: Pass; Hardware: Pass | Single-run hardware (eliminated 270 `iconservicesagent` `Could not make MTLBuffer` errors) |
| [UniXNU/NativeMetal#4](https://github.com/UniXNU/NativeMetal/pull/4) | `fix(objc)`: Fill unaligned `constant` buffer staging at `-commit` instead of encode | `b65246f1c8471052a1ddbc1d6d30d4d99f143da8` | Merged (`e27eb323`) | Build: Pass; Unit: Pass; Hardware: Pass | Single-run hardware (offset-8 post-encode write passed; >256 KiB cap noted in §3) |
| [UniXNU/NativeMetal#5](https://github.com/UniXNU/NativeMetal/pull/5) | `fix(objc)`: Honor per-binding sampler LOD clamps and bias | `d1e8a2098468cc390e308ffc8c5b956da1d55e69` | Merged (`e27eb323`) | Build: Pass; Unit: Pass; Hardware: Pass | Single-run hardware (`lodMaxClamp:0` sampled accurately) |
| [UniXNU/NativeMetal#6](https://github.com/UniXNU/NativeMetal/pull/6) | `feat(objc)`: Support sub-rect copies between tiled/UBWC textures | `1d8afae1737f425c0415d8b1880d3729464b28e6` | Merged (`e27eb323`) | Build: Pass; Unit: Pass; Hardware: Pass | Single-run hardware (private RGBA8 sub-rect copy `status 4`) |
| [UniXNU/NativeMetal#7](https://github.com/UniXNU/NativeMetal/pull/7) | `fix(objc)`: Accept render pipelines with color attachments and no fragment function | `5ea415d1303c20bfeaac8c405bb8759304f16a22` | Merged (`e27eb323`) | Build: Pass; Unit: Pass; Hardware: Pass | Single-run hardware (RenderBox precheck failures 369 → 0; equivalent fix covered in `#11`) |
| [UniXNU/NativeMetal#8](https://github.com/UniXNU/NativeMetal/pull/8) | `fix(objc)`: Signal encoded events when a command buffer fails | `0db204507271129cd337ec027396389c3929a89f` | Merged (`e27eb323`) | Build: Pass; Unit: Pass; Hardware: Pass | Single-run hardware (prevents indefinite waiter hangs) |
| [UniXNU/NativeMetal#9](https://github.com/UniXNU/NativeMetal/pull/9) | `feat(objc)`: Implement Metal 3 dynamic vertex attribute stride (`MTLBufferLayoutStrideDynamic`) | `57654319aaa1e93a6f4023206b881dcb2828dd59` | Merged (`e27eb323`) | Build: Pass; Unit: Pass; Hardware: Pass | Single-run hardware (dynamic-stride triangle passed) |
| [UniXNU/NativeMetal#10](https://github.com/UniXNU/NativeMetal/pull/10) | `perf`: Reduce Metal frontend, bindless, and PM4 commit CPU overhead (community PR) | `769191127f984b708f9de9f536e2451e12d664d2` | Merged (`e27eb323`) | Build: Pass; Unit: Pass; A740 Hardware: Passed in `nm01`–`nm04a` | Chip-agnostic core optimization; A740 120 Hz metrics in [NATIVE_METAL_BRINGUP_REPORT_2026-11-30.md](NATIVE_METAL_BRINGUP_REPORT_2026-11-30.md) |
| [UniXNU/NativeMetal#11](https://github.com/UniXNU/NativeMetal/pull/11) | `feat`: Adreno 750 support, 16-slot vertex input, scoped submit, cross-process `MTLSharedEvent` (community PR) | `768806b1c9022f9c8824b14f3ab8a51a9ba997ef` | Merged (`e27eb323`) | Build: Pass; Unit: Pass; A740 Hardware: Passed in `nm01`–`nm04a` | Stacked on `#10`; overlaps with `#1`, `#7`, `#13`, `#16` resolved cleanly at merge |
| [UniXNU/NativeMetal#12](https://github.com/UniXNU/NativeMetal/pull/12) | `fix(pm4,plan)`: Set `FLUSH_PER_OVERLAP_AND_OVERWRITE` on framebuffer-fetch passes | `f90e39359e34d3483c53b0a26ffa5fc847fdf8f7` | Merged (`e27eb323`) | Build: Pass; Unit: Pass (PM4 ASan + `metal-plan` 20/20); Hardware: Pass | Single-run hardware (32 overlapping triangles all 32/255); companion to `#2` |
| [UniXNU/NativeMetal#13](https://github.com/UniXNU/NativeMetal/pull/13) | `fix(pm4,plan,ffi)`: Keep unpadded linear MSAA resolves in GMEM via `store_cp_blit` + refusal diagnostics | `b044711c75039c496cfdcb41f62c6cf01a7c16bb` | Merged (`e27eb323`) | Build: Pass; Unit: Pass (PM4 ASan + `metal-plan` 22/22); Hardware: Pass | Single-run hardware (`300×150` IOSurface 4× MSAA clear `status 4`); overlaps with `#11` |
| [UniXNU/NativeMetal#14](https://github.com/UniXNU/NativeMetal/pull/14) | `fix(pm4,plan)`: Dynamic A740 guardband + align `A8_UNORM` Sysmem A2D clear to DW3 | `bd5dde33b655570628514f71ccb48312ff6becc0` | Merged (`e27eb323`) | Build: Pass; Unit: Pass (PM4 ASan + `metal-plan` 21/21); Hardware: Pass | Single-run hardware (desktop + A8 mask verification passed) |
| [UniXNU/NativeMetal#15](https://github.com/UniXNU/NativeMetal/pull/15) | `fix(air-to-nir)`: Route large/unbounded `constant` buffers to read-only SSBO, add `fmedian3`, expand pointer tracking (v10) | `5f3fa7fac082074b858f2cc23fda06f86e484011` | Merged (`e27eb323`) | Build: Pass (`-Werror`); Unit: Pass (real Mesa ASan 17/17); Hardware: Pass | Single-run hardware (desktop, CoreImage, Safari regression passed) |
| [UniXNU/NativeMetal#16](https://github.com/UniXNU/NativeMetal/pull/16) | `fix(pm4,objc)`: Program `VFD_DEST_CNTL.WRITEMASK` from shader input `compmask` | `59acfdd83953a67974aa3debd75c4b6fda0969e6` | Merged (`e27eb323`) | Build: Pass; Unit: Pass (PM4 ASan + ObjC 0 err); Hardware: Pass | Single-run hardware (fixed full-screen diagonal streaks and missing icons across Safari/Music/HUD/Control Center) |
| [UniXNU/NativeMetal#17](https://github.com/UniXNU/NativeMetal/pull/17) | `feat(air-to-nir,objc)`: Support `air.get_num_samples.i32/i16` with per-sample-count (1/2/4) specialization | `57adcf19181a8220e1645005c5535bf11c4bdded` | Merged (`e27eb323`) | Build: Pass (`-Werror`); Unit: Pass (real Mesa ASan 14/14 + ObjC 0 err); Hardware: Pass | Single-run hardware (`1/2/4` exact readback, `ANGLE: ERR` zeroed) |
| [UniXNU/NativeMetal#18](https://github.com/UniXNU/NativeMetal/pull/18) | `fix(objc,plan,ffi)`: Pad owned linear RT height to 4 rows, deferred `set*StoreAction:`, and read-only cache fallback | `9007a2d34889ae4739c334531390a10aeb481682` | Merged (`e27eb323`) | Build: Pass; Unit: Pass (`metal-plan` 23/23 + ObjC 0 err); Hardware: Pass | Single-run hardware (desktop regression passed) |
| [UniXNU/NativeMetal#61](https://github.com/UniXNU/NativeMetal/pull/61) | `feat(air-to-nir)`: Consolidated compiler PR (1/3) — sibling MTLB visible functions, SCCP FC pruning, FC manifest precompilation, resource arrays, RO SSBO reorder, AIR metadata reflection C-ABI, indirect local array SSA lowering (`0 a0.x`), and CS `max_waves`/`has_barrier` reflection (supersedes closed `#32`, `#40`–`#44`, and compiler side of `#53`) | `6ec93ca5af58fd18aaeef7e60c272302fb0b498c` | Pending merge | Build: Pass; Unit: Pass (real Mesa `test_air_v6_unit` ASan/UBSan 27/27); Hardware: passed in 3-PR integrated driver (not booted alone) | Standalone on `feat/a740-bringup`, zero file overlap with `#62`; `VTMTSComputeFunction` 0 bad px, `fetch_blend_heavy` 11.0 → 3.85 ms |
| [UniXNU/NativeMetal#62](https://github.com/UniXNU/NativeMetal/pull/62) | `feat(pm4,plan,rust)`: Consolidated core engine PR (2/3) — invalidate `last_pf_valid` on pipeline bind, IB1 close cache clean / stencil guard / `SP_CS_NDRANGE_7`, 4:2:2 raw 16-bit blits, desktop BC1–BC7 + non-whole-block uploads, single-layer UBWC pitch, owned-pool re-init, sRGB/NaN clears, `SB6_FS_TEX` ordering, packed 16-bit formats, GMEM scissor/unaligned/1-draw/index perf, plan arenas, Method 21, emit failure replay, and additive FFI (supersedes closed `#20`, `#26`, `#29`, `#31`, `#33`–`#39`, `#59`, `#60`, and Rust/FFI sides of `#21`, `#28`, `#45`) | `8a5da71fb02ab5ddc2cab6b4ff3271fc8a20981f` | Pending merge | Build: Pass (`arm64e -O3 -fno-exceptions -Werror` + upstream `.mm` syntax compatible); Unit: Pass (`verify_schemas`, `pm4_a740_test` + `compiler_shim_test` ASan/UBSan, Rust 92/92 `-D warnings`); Hardware: passed in 3-PR integrated driver (not booted alone) | Standalone on `feat/a740-bringup`, zero file overlap with `#61`; BC1–BC7 enum aligned with `#19`/`#30`; companion kernel PR [UniXNU/Adreno740#33](https://github.com/UniXNU/Adreno740/pull/33) |
| [UniXNU/NativeMetal#63](https://github.com/UniXNU/NativeMetal/pull/63) | `feat(objc,tests,tools)`: Consolidated ObjC++ runtime PR (3/3) — host test harness `run_objc_tests.py` (mock-AIR and real Mesa), macOS 27 selectors & unified log, linked/preloaded libs & spec cache, shared texture handles, reflection-bounded bindless & pipeline reflection, CoreImage request 5, dedicated compiler lock/QoS/WindowServer RT threads, unaligned `dispatchThreads:` / root BO tracking, BC1–BC7 + non-whole-block uploads, GPU timestamps & `tools/nm-gpubench` (supersedes closed `#22`–`#25`, `#27`, `#46`–`#52`, `#54`–`#58`, and ObjC sides of `#21`, `#28`, `#45`, `#53`) | `f3ee25430be1c79b3307ff1e874ab0ca44a5b78e` | Pending merge | Build: Pass; Unit: Pass (`run_objc_tests.py` mock-AIR 29/29 + real Mesa 30/30); Hardware: Pass (exact 0-byte-diff driver tree verified on `sheng`) | Linearly stacked on `#61` + `#62` (rebase after `#61`/`#62` merge); Photos grid/originals, Activity Monitor icons, App Store, Stage Manager all clean |
| [UniXNU/Adreno740#33](https://github.com/UniXNU/Adreno740/pull/33) | `feat(abi,submit)`: Method 21 variable-size submit manifest (kernel side; plus `NativeAdrenoClient::open` capability-flag fix) | `2e63cfe8074b56324c7037fb24a935b8058b50e5` | Pending merge | Build: host ASan/UBSan tests pass, kernel-mode `build-arm-driver.py` not run; Hardware: a downstream kernel with the same wire format + `#62` sent every submit through Method 21 | Host tests + single-run hardware (downstream kernel) |

> Note: The 40 individual PRs `UniXNU/NativeMetal#20`–`#29` and `#31`–`#60` were closed on 2026-12-02 and consolidated into `#61`–`#63` together with the four newly diagnosed hardware fixes.

### Deferred Local Base Changes (To Be Diff-Aligned After `#10` / `#11` Merge)

- **macOS 27 selector coverage + extended desktop pixel formats + live-VM hangcheck + CoreImage SPI stitching gate**: Substantial overlap exists with `#10` / `#11` (recoverable hangcheck preserving SMMU VA generation, extended desktop pixel formats, CoreImage DAG stitching, and `os_unfair_lock` replacement); any remaining delta will be submitted cleanly against the merged baseline.

---

## 3. Confirmed Negative Results and System Boundaries

1. **Adreno 740 does not support 8 bpp single-plane UBWC**:
   - Baseline: `UniXNU/NativeMetal` `ed1ac63e`; `sheng` Adreno 740, macOS 27.3 `26C5035r`.
   - Observation: Enabling UBWC on private `A8Unorm`/`R8Unorm` samples all zeros and corrupts subsequent linear R8 sampling in the same command buffer; pinned Mesa `85fda3b36405` sets `has_8bpp_ubwc = false` on A740.
   - Boundary: Keep 8 bpp single-plane formats on linear/TILE6_3 (see `#1`).
2. **CoreAnimation full-screen diagonal streaks and missing icons were caused by VFD `WRITEMASK`, not raster order or dynamic stride**:
   - Baseline: Local integration build with `#1`–`#9` and `#12`; `sheng` Adreno 740.
   - Observation: Neither self-overlap serialization (`#12`) nor dynamic stride (`#9`) removed the streaks; `MTLVertexFormatFloat2 -> float4 [[attribute(0)]]` read back `.z = 38.8428, .w = 0.2803` (stale SP register contents) because `VFD_DEST_CNTL_INSTR.WRITEMASK` was truncated to format width `0x3`, masking VFD's default `(0, 0, 1)` fill. Programming from shader `compmask` fixed it cleanly (see `#16`).
3. **Unaligned `constant` buffer staging `> 256 KiB` cap**:
   - `#4` moved unaligned `constant` buffer staging to `-commit`, fixing post-encode writes, but the 256 KiB chunk cap still truncates reads at offset 320,000 B; replace with remainder-offset binding in §4 P2.
4. **Photos grid thumbnail corruption and Activity Monitor small-icon artifacts were caused by missing PM4 `last_pf_valid` invalidation (not BC7 decoding or ir3 scheduling)**:
   - Baseline: `UniXNU/NativeMetal` `87877edc` (`nm03` `7d113aa` added `last_pf_valid` caching); `sheng` Adreno 740, macOS 27.3 `26C5035r`.
   - Observation: Single-PSO 4080×240 BC7 atlas decoding matched Apple Silicon bit-for-bit (0/61200 block diffs), and `NM_DISABLE_SDS`/`NM_V2_DISABLE_GMEM_IB2`/`IR3_SHADER_DEBUG=nodescprefetch` had no effect; switching between two pipelines sharing an identical 32-byte `_fsPrefetch` in the same render pass (`pso_plain -> pso_bc7`) deterministically corrupted 34/34 sprites with `{0, 255}` saturated garbage, whereas inserting a `count=2` bridge draw (breaking `memcmp == 0`) dropped errors to 0/17. Root cause: `emit_render_pipeline_state[_dynamic]` writes `SP_PS_INITIAL_TEX_LOAD_CNTL(.count = 0)` inline without invalidating `pstate.last_pf_valid` (fixed in `#62`).
5. **Adreno 740 `MERGEDREGS` indirect local GPR array (`r<a0.x + K>` → `hr`) +4-cycle delay hazard**:
   - Baseline: `UniXNU/NativeMetal` `87877edc` + pinned Mesa `85fda3b36405`; `sheng` Adreno 740.
   - Observation: VideoToolbox `VTMTSComputeFunction` lowered a local `uint[32]` indirect array to `mov.u32u32 r_full, r<a0.x + K>` followed 4 cycles later by half-reg `hr` reads, corrupting HEIF decode into alternating magenta/green scanlines. Enabling `force_indirect_unrolling |= nir_var_function_temp` with if-else fallback eliminated all `a0.x` indexing and resolved the corruption (fixed in `#61`).
6. **Disproved / non-GPU root causes**:
   - **Blank AVIF images**: ImageIO reports `AVIF initImage failed err=-39` (CPU/VideoToolbox decode failure, not Metal).
   - **WindowServer color matrix log**: `Failed to set ICC matrix/curve 0xE00002C7` originates in display color management, not Metal.
   - **Silent Music playback**: Legacy Python sidecar `MusicKit.js` returned `CONTENT_EQUIVALENT`; switching to `UniXNU` `main` (`5659aef`, in-process C++ EME) removed that dependency.
   - **First-submit-only host-import cache clean / triangle-strip `[[flat]]` provoking vertex / post-IOSurface CPU overwrite hypotheses**: All disproved against Apple Silicon on `sheng` (0 errors).

---

## 4. `NativeMetal` Performance Optimization and Follow-Up TODOs (Phase 5 / Phase 6)

> Deduplicated and ordered against [README.md](README.md) §4, [M2V_REFERENCE_BASELINE.md](M2V_REFERENCE_BASELINE.md), and PRs `#10` / `#11`. Every optimization must follow `CONTRIBUTING.md §4` with interleaved A/B at `gpu-dcvs-min=8` (680 MHz) reporting `CTL_FLUSH` FPS, P50/P95/P99, and Wired memory.

### P0: 120 Hz Quantitative Baseline and Frontend CPU Submit Tax Reduction

- [x] **PERF-1 (Merge and verify `UniXNU/NativeMetal#10` plus `nm01`–`nm04a` frontend/PM4 reductions)**
  - Progress status: Completed (`#10` merged at `e27eb323`, followed in `nm01`–`nm04a` by intra-BO IB2 outlining, `OPT-NM1` GMEM `[[color(0)]]`, immutable PSO `CP_SET_DRAW_STATE`, `PERF-2` 4 MiB PM4 Ring Arena, immutable-RO imports, and Draw Bundle FFI; pushed at `9cc52aeb` / `87877edc`)
  - Hardware outcome: On `sheng` (`gpu-dcvs-min=8`, `3048×2032 @ 120 Hz`), `nm04a` measured `obs5_blur_chain_3k_window` at `119.36 fps` (`P50 8.32 / P99 9.07 ms`, `0%` dup), `obs5_fetch_blend_heavy` at `2.474–2.502 ms` (`2.35×` faster P99 than `m2v`), Wired `1,207–1,617 MiB`, and peak BO `426 MiB`; see [NATIVE_METAL_BRINGUP_REPORT_2026-11-30.md](NATIVE_METAL_BRINGUP_REPORT_2026-11-30.md).
- [x] **PERF-2 (Establish `NativeMetal` 120 Hz hardware quantitative baseline)**
  - Progress status: Completed (4 consecutive 360 s `bot-debug` / `P1DISP01` / `Obs5Bench` runs `nm01`–`nm04a` documented in [NATIVE_METAL_BRINGUP_REPORT_2026-11-30.md](NATIVE_METAL_BRINGUP_REPORT_2026-11-30.md) and [reviews/NM04A_FINAL_AUDIT.md](reviews/NM04A_FINAL_AUDIT.md); 3 desktop interaction scenes remain for `nm04b` `OPT-NM2` A740 HW VSC binning, and manual real-app checks remain pending)

### P1: Cold-Start Shader Compilation Latency and Kernel Submit/Sync Tax

- [x] **PERF-3 (Expand offline precompiled AIR seed corpus and cross-process shared cache)**
  - Progress status: Completed (`air-cache-v25.nmpack` expanded to `9,669` `.nmir3` entries / `48.16 MiB` with `376 KiB` index + `pread()` avoiding per-process copies; `sheng` cleared the `195/195` on-device ShaderCache hard gate with `62,428` shared system entries and `+0` new `.nmir3` disk writes across reboots in R14 / R16, see [../reports/TestTodo.md](../reports/TestTodo.md) §3)
- [ ] **PERF-4 (Break up the global shader compilation mutex)**
  - Progress status: Pending
  - Scope: Audit and narrow the global lock around `air-to-nir` / IR3 compilation so parallel pipeline creation does not serialize main threads or `WebKit.GPU`.
- [x] **PERF-5 (Adopt variable-length/scoped submit ABI and shorten `-commit` lock hold)**
  - Progress status: Completed (`Method 21` variable-size submit manifest enabled across `Adreno740` + `NativeMetal@b264bf8`, combined with R14–R16 single-lock compute bundle commit, per-CB local sub-bump arenas, zero-copy borrowed PM4 TLS emit, and range-scoped `dc cvac`; R16 measured `175 us/submit` across `5,744` calls with `0` failures, see [../reports/TestTodo.md](../reports/TestTodo.md) §4–§5)
- [ ] **PERF-6 (Cross-process `MTLSharedEvent` and timeout wait semantics)**
  - Progress status: Pending
  - Scope: Complete cross-process `IOSurfaceSharedEvent` support from `#11` and implement `encodeWaitForEvent:value:timeout:` timeout handling to avoid cross-process sync stalls in Safari/WebKit.

### P2: GPU GMEM / UBWC / Pass Fusion / FP16 and Long-Soak Memory Stability

- [ ] **PERF-7 (GMEM epilogue barrier ordering and redundant resolve / cache maintenance cleanup)**
  - Progress status: Pending
  - Scope: Audit `CACHE_INVALIDATE7` vs `CP_WAIT_MEM_WRITES` ordering at GMEM epilogue and eliminate unnecessary resolves and redundant `CACHE_CLEAN` / `CP_WAIT_FOR_IDLE`.
- [ ] **PERF-8 (Liquid Glass / QuartzCore GMEM cost model and legal pass-fusion tuning)**
  - Progress status: Pending
  - Scope: Tune the GMEM tile cost model and pass-fusion rules for `3048×2032` multi-layer blur chains (`backdrop-filter`, rounded shadows, desktop compositing) targeting `m2v`'s `obs5_blur_chain_offscreen` `P50 2.26 ms`.
- [ ] **PERF-9 (Verify `>=16 bpp` private render target UBWC write/sample closure)**
  - Progress status: Pending
  - Scope: While keeping 8 bpp UBWC disabled (`#1`), validate UBWC compression bandwidth gains on `BGRA8` / `RGBA16F` private RTs (hardware ceiling: Private is `4.2×–7.1×` faster than Linear).
- [ ] **PERF-10 (Milestone 0B: Investigate why Adreno 740 FP16 throughput did not double)**
  - Progress status: Pending
  - Scope: Root-cause why `alu_fp16_fma` (`746 GFLOPS`) matched `alu_fp32_fma` (`743 GFLOPS`) instead of doubling (check `air-to-nir` fp16 preservation, IR3 half-precision packing, and OPP clocks).
- [ ] **PERF-11 (`constant` buffer remainder-offset binding, 16-slot vertex input, and protocol completion)**
  - Progress status: Pending
  - Scope: Replace unaligned `constant` staging with remainder-offset binding (removing the 256 KiB cap and copy BO); validate `#11`'s 16-slot vertex input for ANGLE; evaluate occlusion queries and bicubic filtering.
- [ ] **PERF-12 (Memory pressure governance and Phase 6 long-soak acceptance)**
  - Progress status: Pending
  - Scope: Trim BO pools, staging arenas, and IOSurface import LRUs proactively under memory pressure; complete Phase 6 acceptance on `sheng` (10 min idle `wired ≤ +128 MiB`, 100 app launch/close cycles `≤ +256 MiB`, 2 h mixed soak, 100 injected GPU resets, WebGL/WebGPU, and H.264/HEVC/P010 playback).
