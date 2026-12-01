# `NativeMetal` (Adreno 740) Desktop Rendering Progress and Performance Optimization Tracker

> **Language**: [简体中文](../../native-metal/TODO_TRACKER.md) | English

- **Last Updated**: 2026-12-01
- **Hardware Safety Limit**: Use only RAM `fastboot boot` and read-only TWRP `dd` on `sheng`; flashing or erasing UFS is strictly prohibited
- **Hardware Baseline**: Xiaomi Pad 6S Pro (`sheng`, 12 GiB, SM8550-AB, Adreno 740 `chip_id=0x43050a01`, `3048×2032 @ 120 Hz`), macOS 27.3 `26C5035r`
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
| [UniXNU/NativeMetal#20](https://github.com/UniXNU/NativeMetal/pull/20) | `fix(pm4-a740)`: Accept `stride × height` array pitch on single-layer UBWC/TILE6_3 views (no longer require a match with the UBWC layer size or 4 KiB alignment) | `549d95a40ad3c063452f4e93ff240555bb19c07b` | Pending merge | Build: Pass; Unit: Pass (new test red then green, `pm4_a740_test` ASan/UBSan + `cargo test` 78/0); Hardware: same change passed downstream, port not verified | Single-run hardware (root cause of WindowServer fb-fetch batches dropped with `-12`: lost UI after Stage Manager restore and on glass layers; three dumped batches replayed and fixed on host) |
| [UniXNU/NativeMetal#21](https://github.com/UniXNU/NativeMetal/pull/21) | `fix(backend,objc)`: Re-initialize recycled owned-pool textures like fresh BOs (zero the UBWC pixel area; zero TILE6_3 / linear and mark CPU-written) | `ddfac717081bb8f235d9b088409571996f509102` | Pending merge | Build: Pass; Unit: Pass (new Rust test red then green, `cargo test` 79/0; `.mm` syntax check 0/0); Hardware: same change passed downstream, port not verified | Source review + downstream hardware (no isolated A/B) |
| [UniXNU/NativeMetal#22](https://github.com/UniXNU/NativeMetal/pull/22) | `fix(objc)`: Treat write *declarations* on GPU read-only resources (`useResource:` write usage, bindings without reflection) as reads; definite writes still fail | `9730a7c1777b2e2ce9c8c1b202c190b9be952790` | Pending merge | Build: Pass (`.mm` syntax check 0/0); Unit: Not verified (no upstream ObjC test harness); Hardware: same change passed downstream, port not verified | Single-run hardware (Music/Activity Monitor/Safari icon render check restored, 0 command-buffer errors in the unified log) |
| [UniXNU/NativeMetal#23](https://github.com/UniXNU/NativeMetal/pull/23) | `fix(objc)`: Mark vertex buffers dirty when `setCullMode:` / `setFrontFacingWinding:` / `setTriangleFillMode:` re-emit pipeline state (pipeline emission resets `VFD_CNTL_0`) | `03526a4ac1ddb7563c2ea952bb97590345eed21a` | Pending merge | Build: Pass (`.mm` syntax check 0/0); Unit: Not verified (no upstream ObjC test harness); Hardware: not reproduced separately | Source review |
| [UniXNU/NativeMetal#24](https://github.com/UniXNU/NativeMetal/pull/24) | `fix(objc)`: Publish the cached texture descriptor once through an atomic state, removing a data race where concurrent encoders could copy a half-written descriptor | `c2d1e25c3caa8160308365843ff5b30acde9d255` | Pending merge | Build: Pass (`.mm` syntax check 0/0); Unit: Not verified; Hardware: same scheme ran downstream without regressions, port not verified | Source review |
| [UniXNU/NativeMetal#25](https://github.com/UniXNU/NativeMetal/pull/25) | `fix(objc)`: Reject unmapped pixel formats (`NM_FMT_NONE`) at texture creation in device `newTexture` / `newLinearTexture` / `heapTextureSizeAndAlign` | `240078e609c46a69a5252c82a6946d4bd963506d` | Pending merge | Build: Pass (`.mm` syntax check 0/0); Unit: Not verified; Hardware: same change ran downstream, port not verified | Source review |
| [UniXNU/NativeMetal#26](https://github.com/UniXNU/NativeMetal/pull/26) | `fix(pm4-a740)`: sRGB-encode R8/RG8 sRGB GMEM clears; pack NaN clear components as 0 (was NaN-to-integer undefined behaviour) | `b234ca9c192a4ba17c5eec1cfea1c5647c74ca74` | Pending merge | Build: Pass; Unit: Pass (new test red then green, UBSan flags the NaN cast; `cargo test` 78/0); Hardware: Not verified | Build/unit |
| [UniXNU/NativeMetal#27](https://github.com/UniXNU/NativeMetal/pull/27) | `fix(objc)`: Reuse one `IOSurfaceSharedEventListener` per `MTLSharedEventListener` (each `notifyListener:` used to create a Mach port and dispatch source) | `93e1dec9198cfa02f3bbbd315adb42a1cf670f6d` | Pending merge | Build: Pass (`.mm` syntax check 0/0); Unit: Not verified; Hardware: same change ran downstream, port not verified | Source review |
| [UniXNU/NativeMetal#28](https://github.com/UniXNU/NativeMetal/pull/28) | `feat(ffi,objc,tools)`: Opt-in real GPU command-buffer timestamps (`NM_GPU_TIMESTAMPS=1`, samples `CP_ALWAYS_ON_COUNTER` at start and end) and the `tools/nm-gpubench` benchmark | `5eb813321412a95796abe9e557b82fc3e6723dbd` | Pending merge | Build: Pass; Unit: Pass (new FFI test, `cargo test` 79/0; `.mm` syntax check 0/0); Hardware: same change passed downstream, port not verified | Single-run hardware (5 rounds × 60 iterations, all GPU spans positive, rounds within 2%; see the §1 comparison) |
| [UniXNU/NativeMetal#29](https://github.com/UniXNU/NativeMetal/pull/29) | `feat(pm4,ffi,tools)`: On an emit failure, record the check that fired (`file:line`, command index, opcode), dump the first 3 failing batches per process with the emit config to `/private/var/tmp/NativeAdrenoMetal.cache/` (`NMEMITF2`), plus the host replay tool `tools/nm-emit-replay` | `5713f7538e2f23cbab379f8a3a3c9abd022e22f9` | Pending merge | Build: Pass; Unit: Pass (`pm4_a740_test` records and clears failure sites, `cargo test` 78/0); Hardware: same change passed downstream, port not verified | Single-run hardware (traced WindowServer `-12` to the SYSMEM framebuffer-fetch descriptor check, leading to `#20`) |
| [UniXNU/NativeMetal#31](https://github.com/UniXNU/NativeMetal/pull/31) | `build(pm4-a740): allow building the emitter with -fno-exceptions` | `e73e76d47b664d8db19b763ad5f25d669afbf53c` | Pending merge | Build: Pass; Unit: Pass; Hardware: passed in the integration build (not tested alone) | Build/unit + single-run hardware (integration build) |
| [UniXNU/NativeMetal#32](https://github.com/UniXNU/NativeMetal/pull/32) | `test(air-to-nir): expect a constant-null load to lower to zero` | `af3437c03b87287ac48cbcd88fe7adf8d16aa5ed` | Pending merge | Build: Pass; Unit: Pass; Hardware: passed in the integration build (not tested alone) | Build/unit + single-run hardware (integration build) |
| [UniXNU/NativeMetal#33](https://github.com/UniXNU/NativeMetal/pull/33) | `fix(pm4-a740): load SB6_FS_TEX after each framebuffer-fetch SP_UPDATE_CNTL` | `861672866643d61324198e6f3f2ebb40489b6dc5` | Pending merge | Build: Pass; Unit: Pass; Hardware: passed in the integration build (not tested alone) | Build/unit + single-run hardware (integration build) |
| [UniXNU/NativeMetal#34](https://github.com/UniXNU/NativeMetal/pull/34) | `fix(pm4-a740): pack RGB9E5 and SNORM16 clear colours like Mesa` | `d20c9a8d70be1e7bd07723381faeb5a3ad2f7922` | Pending merge | Build: Pass; Unit: Pass; Hardware: passed in the integration build (not tested alone) | Build/unit + single-run hardware (integration build) |
| [UniXNU/NativeMetal#35](https://github.com/UniXNU/NativeMetal/pull/35) | `perf(plan,pm4-a740): store unaligned 1x colour attachments with exact-rect CP_BLIT` | `c0405f39b503655e7aa6240c1e03fdb38c371591` | Pending merge | Build: Pass; Unit: Pass; Hardware: passed in the integration build (not tested alone) | Build/unit + single-run hardware (integration build) |
| [UniXNU/NativeMetal#36](https://github.com/UniXNU/NativeMetal/pull/36) | `perf(plan): render single-draw Load+Store passes in SYSMEM` | `f66b2d2eb59f0d63f8f88319b40a9f0364c48e0e` | Pending merge | Build: Pass; Unit: Pass; Hardware: passed in the integration build (not tested alone) | Build/unit + single-run hardware (integration build) |
| [UniXNU/NativeMetal#37](https://github.com/UniXNU/NativeMetal/pull/37) | `perf(pm4-a740): clip GMEM load/store to the scissor union and skip tiles outside it` | `bd1636bf7ffe07649b938db37cd3d9ec5f450790` | Pending merge | Build: Pass; Unit: Pass; Hardware: passed in the integration build (not tested alone) | Build/unit + single-run hardware (integration build) |
| [UniXNU/NativeMetal#38](https://github.com/UniXNU/NativeMetal/pull/38) | `perf(pm4-a740): index per-segment BO refs and pass-level BO sets` | `514a53f4edad4b14265de476ba765e0261de3b66` | Pending merge | Build: Pass; Unit: Pass; Hardware: passed in the integration build (not tested alone) | Build/unit + single-run hardware (integration build) |
| [UniXNU/NativeMetal#39](https://github.com/UniXNU/NativeMetal/pull/39) | `perf(pm4-a740): check IB capacity once per packet` | `ed01b284985686f8715df5280730d8522a24236e` | Pending merge | Build: Pass; Unit: Pass; Hardware: passed in the integration build (not tested alone) | Build/unit + single-run hardware (integration build) |
| [UniXNU/NativeMetal#40](https://github.com/UniXNU/NativeMetal/pull/40) | `fix(air-to-nir): resolve visible functions from sibling MTLB entries and mangled names` | `0d3c9006c0a4f89b1dcb123578671e581aabcb59` | Pending merge | Build: Pass; Unit: Pass; Hardware: passed in the integration build (not tested alone) | Build/unit + single-run hardware (integration build) |
| [UniXNU/NativeMetal#41](https://github.com/UniXNU/NativeMetal/pull/41) | `fix(air-to-nir): prune function-constant-dead blocks with SCCP before CFG lowering` | `69bc240832a5740d8f34e017a4877feffb2b73d3` | Pending merge | Build: Pass; Unit: Pass; Hardware: passed in the integration build (not tested alone) | Build/unit + single-run hardware (integration build) |
| [UniXNU/NativeMetal#42](https://github.com/UniXNU/NativeMetal/pull/42) | `feat(air-to-nir): precompile FC-specialized variants from a manifest and log them opt-in` | `1412be333e39db914f501a55c1fe9978cf438d97` | Pending merge | Build: Pass; Unit: Pass; Hardware: passed in the integration build (not tested alone) | Build/unit + single-run hardware (integration build) |
| [UniXNU/NativeMetal#43](https://github.com/UniXNU/NativeMetal/pull/43) | `fix(air-to-nir): support resource array arguments and keep texture pointer provenance` | `c593ebbd23e29f9e4c564b2042a20f4f13d43b1c` | Pending merge | Build: Pass; Unit: Pass; Hardware: passed in the integration build (not tested alone) | Build/unit + single-run hardware (integration build) |
| [UniXNU/NativeMetal#44](https://github.com/UniXNU/NativeMetal/pull/44) | `perf(air-to-nir): let read-only buffer loads reorder so ir3 can preload them` | `052f9f19e536ed06c246b129cdac95ed03dcd9f3` | Pending merge | Build: Pass; Unit: Pass; Hardware: passed in the integration build (not tested alone) | Build/unit + single-run hardware (integration build) |
| [UniXNU/NativeMetal#45](https://github.com/UniXNU/NativeMetal/pull/45) | `test(objc): cover WindowServer client-storage linear-texture geometries` | `c70ef8fb3b2e941bdbee6d7c8b72c946c032d910` | Pending merge | Build: Pass; Unit: Pass; Hardware: passed in the integration build (not tested alone) | Build/unit + single-run hardware (integration build) |
| [UniXNU/NativeMetal#46](https://github.com/UniXNU/NativeMetal/pull/46) | `fix(objc): answer the Metal selectors macOS 27 clients call unconditionally` | `39c09d2db4e19e215b68f679e81d46a1299da289` | Pending merge | Build: Pass; Unit: Pass; Hardware: passed in the integration build (not tested alone) | Build/unit + single-run hardware (integration build) |
| [UniXNU/NativeMetal#47](https://github.com/UniXNU/NativeMetal/pull/47) | `feat(objc): log driver refusals under org.unixnu.nativemetal, once per cause` | `efd6760a645ec8cb6561f2a029589195864ff5bf` | Pending merge | Build: Pass; Unit: Pass; Hardware: passed in the integration build (not tested alone) | Build/unit + single-run hardware (integration build) |
| [UniXNU/NativeMetal#48](https://github.com/UniXNU/NativeMetal/pull/48) | `fix(objc): collect MTLLinkedFunctions.groups and deduplicate linked functions` | `16136bf6ffa9a7d85b634b62bffe40159db42a65` | Pending merge | Build: Pass; Unit: Pass; Hardware: passed in the integration build (not tested alone) | Build/unit + single-run hardware (integration build) |
| [UniXNU/NativeMetal#49](https://github.com/UniXNU/NativeMetal/pull/49) | `fix(objc): link functions from preloaded and compile-option libraries` | `6dc2b1114a418db41ed62e6b7edf4a97e04b49f2` | Pending merge | Build: Pass; Unit: Pass; Hardware: passed in the integration build (not tested alone) | Build/unit + single-run hardware (integration build) |
| [UniXNU/NativeMetal#50](https://github.com/UniXNU/NativeMetal/pull/50) | `perf(objc): reuse a library's compiled specializations in memory` | `593c830b29f94d78a91f19380a4c92ca66761837` | Pending merge | Build: Pass; Unit: Pass; Hardware: passed in the integration build (not tested alone) | Build/unit + single-run hardware (integration build) |
| [UniXNU/NativeMetal#51](https://github.com/UniXNU/NativeMetal/pull/51) | `feat(objc): support shared texture handles` | `9e8f1623348f321105de02048990af2bbe63121c` | Pending merge | Build: Pass; Unit: Pass; Hardware: passed in the integration build (not tested alone) | Build/unit + single-run hardware (integration build) |
| [UniXNU/NativeMetal#52](https://github.com/UniXNU/NativeMetal/pull/52) | `fix(objc): size graphics bindless slices to cover reflected slots` | `7c07715a628e09bf2cfa819b859823ec56801a7f` | Pending merge | Build: Pass; Unit: Pass; Hardware: passed in the integration build (not tested alone) | Build/unit + single-run hardware (integration build) |
| [UniXNU/NativeMetal#53](https://github.com/UniXNU/NativeMetal/pull/53) | `feat(objc): report pipeline and function reflection` | `1b5b0564e313ad8bdc7aaf78e9dfbefaa09410d6` | Pending merge | Build: Pass; Unit: Pass; Hardware: passed in the integration build (not tested alone) | Build/unit + single-run hardware (integration build) |
| [UniXNU/NativeMetal#54](https://github.com/UniXNU/NativeMetal/pull/54) | `fix(objc): link Core Image filter functions in the driver (MTLCompiler request 5)` | `e774054fd7e1fec795e9263f04afeac455ace6a2` | Pending merge | Build: Pass; Unit: Pass; Hardware: passed in the integration build (not tested alone) | Build/unit + single-run hardware (integration build) |
| [UniXNU/NativeMetal#55](https://github.com/UniXNU/NativeMetal/pull/55) | `perf(objc): range-check bytesNoCopy anchors before loading their weak owner` | `d7c7ea893b60c40ba25dee37bd3096f6d5dfaade` | Pending merge | Build: Pass; Unit: Pass; Hardware: passed in the integration build (not tested alone) | Build/unit + single-run hardware (integration build) |
| [UniXNU/NativeMetal#56](https://github.com/UniXNU/NativeMetal/pull/56) | `perf(objc): run AIR compiles under their own lock, not the device-state lock` | `7623a0763beba5031833b18045c19999d8d19db9` | Pending merge | Build: Pass; Unit: Pass; Hardware: passed in the integration build (not tested alone) | Build/unit + single-run hardware (integration build) |
| [UniXNU/NativeMetal#57](https://github.com/UniXNU/NativeMetal/pull/57) | `perf(objc): run async shader compiles at the caller's QoS` | `bdaa1d5d97d0ac31400d5c708c0d0dbbf4ab7a4b` | Pending merge | Build: Pass; Unit: Pass; Hardware: passed in the integration build (not tested alone) | Build/unit + single-run hardware (integration build) |
| [UniXNU/NativeMetal#58](https://github.com/UniXNU/NativeMetal/pull/58) | `perf(objc): run WindowServer submit and completion work on real-time threads` | `0dab69d6ca68ae5de45b6d5546623c616e2097f0` | Pending merge | Build: Pass; Unit: Pass; Hardware: passed in the integration build (not tested alone) | Build/unit + single-run hardware (integration build) |
| [UniXNU/NativeMetal#59](https://github.com/UniXNU/NativeMetal/pull/59) | `perf(ffi): pool command plans and record without per-draw heap lists` | `0c160d0a7ed6ec43af18470dd7ede84bc741928c` | Pending merge | Build: Pass; Unit: Pass; Hardware: passed in the integration build (not tested alone) | Build/unit + single-run hardware (integration build) |
| [UniXNU/NativeMetal#60](https://github.com/UniXNU/NativeMetal/pull/60) | `feat(backend): submit manifests through Adreno740 Method 21 when offered` | `3a26cbc48d0b1175bcbe8e8ea74bb3c8dc2c258b` | Pending merge | Build: Pass; Unit: Pass; Hardware: passed in the integration build (not tested alone) | Build/unit + single-run hardware (integration build) |
| [UniXNU/Adreno740#33](https://github.com/UniXNU/Adreno740/pull/33) | `feat(abi,submit)`: Method 21 variable-size submit manifest (kernel side; plus `NativeAdrenoClient::open` capability-flag fix) | `2e63cfe8074b56324c7037fb24a935b8058b50e5` | Pending merge | Build: host ASan/UBSan tests pass, kernel-mode `build-arm-driver.py` not run; Hardware: a downstream kernel with the same wire format + #60 sent every submit through Method 21 | Host tests + single-run hardware (downstream kernel) |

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
4. **Disproved / non-GPU root causes**:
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

- [ ] **PERF-3 (Expand offline precompiled AIR seed corpus and cross-process shared cache)**
  - Progress status: Pending
  - Scope: First-time compilation of RenderBox (`path_exterior`, `filter_blur`, `primitive_image`, `filter_distance`), QuartzCore specialized shaders, and WebKit/ANGLE MSAA shaders currently takes ~1 s each on cold start. Expand the precompiled seed corpus and strengthen read-only system cache hits for sandboxed processes with `#11` / `#18`.
- [ ] **PERF-4 (Break up the global shader compilation mutex)**
  - Progress status: Pending
  - Scope: Audit and narrow the global lock around `air-to-nir` / IR3 compilation so parallel pipeline creation does not serialize main threads or `WebKit.GPU`.
- [ ] **PERF-5 (Adopt scoped-import submit ABI and shorten `-commit` lock hold)**
  - Progress status: Pending
  - Scope: Validate `#11`'s `NativeAdrenoAbiSubmitScoped` (160-entry scoped submit with 3104 B fallback) and `HashMap` lease dedup on Adreno 740; shorten the `-commit` critical section and cut redundant syscalls on completion.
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
