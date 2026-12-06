# `sheng` GPU and Display Boot-Args Reference

> **Language**: [简体中文](../../m2v/GPU_BOOT_ARGS_REFERENCE.md) | English

This document lists graphics, display, and memory boot arguments exposed by `AdrenoMetal`, `Adreno740`, `GopFramebuffer`, and `DarwinBoot`. Every optimization enabled by default retains a `=0` fallback toggle for fault isolation and same-binary A/B testing.

> [!NOTE]
> Arguments or tightened defaults marked **`[Pending upstream]`** exist only on the integration branch (`CrossDarwin/*` `integrate/prs-2026-12-01` or linked upstream Draft PRs) and are not yet merged into `UniXNU/*:main`.

## 1. Passing Arguments

Pass space-separated flags via kernel `boot-args`. Example:

```text
gpu-dcvs-min=8 m2v-inline=0 tu-autotune=0
```

## 2. `AdrenoMetal` / `metal2vulkan` / Turnip Arguments

Parsed by `AdrenoMetal/NativeAdrenoMetalPlugin.mm` and translated into environment variables:

| Boot-Arg | Default | Environment Variable | Effect |
| --- | --- | --- | --- |
| `m2v-dyn-fb=0` | Enabled | `METAL2VULKAN_DYN_FEEDBACK_LOOP=0` | Disable dynamic feedback loop and fall back to static feedback bits |
| `m2v-ds-prune=0` | Enabled `[Pending upstream]` | `NATIVE_METAL_DS_PRUNE=0` | `[Pending upstream]` ([AdrenoMetal#81](https://github.com/UniXNU/AdrenoMetal/pull/81) / integration branch) Disable separate depth/stencil redundant transfer pruning |
| `m2v-ds-continue=0` | Enabled `[Pending upstream]` | `NATIVE_METAL_DS_CONTINUE=0` | `[Pending upstream]` ([AdrenoMetal#81](https://github.com/UniXNU/AdrenoMetal/pull/81) / integration branch) Disable separate depth/stencil continuation optimization |
| `m2v-ds-shared=1` / `=0` | Disabled `[Pending upstream]` | `NATIVE_METAL_DS_SHARED=1` / `0` | `[Pending upstream]` ([AdrenoMetal#82](https://github.com/UniXNU/AdrenoMetal/pull/82) / integration branch) Opt-in shared depth/stencil storage (also honors `NativeAdrenoMetal.ds-shared` / `NativeAdrenoMetal.ds-shared-disabled` markers; explicit disable wins over enable) |
| `m2v-ds-native=1` | Disabled `[Pending upstream]` | `NATIVE_METAL_DS_NATIVE=1` | `[Pending upstream]` ([UniXNU#338](https://github.com/UniXNU/UniXNU/pull/338) / integration branch) Experimental toggle: request the versioned native split D/S runtime path only (also honors `NativeAdrenoMetal.ds-native` marker); does not enable the unregistered Mesa compiler patch |
| `m2v-ds-feedback=1` | Disabled `[Pending upstream]` | `NATIVE_METAL_DS_FEEDBACK=1` | `[Pending upstream]` ([AdrenoMetal#81](https://github.com/UniXNU/AdrenoMetal/pull/81) / integration branch) Opt-in native depth/stencil feedback comparison path (also honors `NativeAdrenoMetal.ds-feedback` marker) |
| `m2v-fe-dedup=0` | Enabled | `METAL2VULKAN_FE_DEDUP=0` | Disable frontend/runtime render-state deduplication |
| `m2v-pass-fusion=0` | Enabled | Unset `METAL2VULKAN_PASS_FUSION` | Disable safe adjacent render-encoder fusion within the same CB |
| `m2v-fb-inpass=0` | Enabled | Unset `METAL2VULKAN_FB_INPASS` | Disable in-pass `BY_REGION` feedback barrier and lazy pass start |
| `m2v-surface-use-cmdbuf=0` | Enabled | `METAL2VULKAN_SURFACE_USE_CMDBUF=0` | Revert render-server IOSurface use-count to texture lifetime (for C2 isolation) |
| `m2v-inline=0` / `m2v-inline-encode=0` | Enabled | Unset `METAL2VULKAN_INLINE_ENCODE` | Disable caller-thread inline encoding and restore dedicated encoder thread |
| `m2v-lazy-staging=0` | Enabled | Unset `METAL2VULKAN_LAZY_STAGING` | Disable lazy staging-memory allocation |
| `m2v-trim-reserves=0` | Enabled | Unset `METAL2VULKAN_TRIM_RESERVES` | Disable idle reserve / `PlaceBlock` memory trimming |
| `m2v-reserve-idle-ms=N` | Unset (runtime default; integration `[Pending upstream]` sets `2000`) | `METAL2VULKAN_RESERVE_IDLE_MS=N` | Set idle reserve trim timeout in milliseconds |
| `m2v-reserve-low-water-mb=N` | Unset (runtime default) | `METAL2VULKAN_RESERVE_LOW_WATER_MB=N` | Override reserve trim low-water mark in MiB |
| `m2v-purge-age-ms=N` | Unset `[Pending upstream]` | `NATIVE_METAL_PURGE_AGE_MS=N` | `[Pending upstream]` Override purgeable resource aging threshold in milliseconds |
| `m2v-import-idle-ms=N` | Unset `[Pending upstream]` | `NATIVE_METAL_IMPORT_IDLE_MS=N` | `[Pending upstream]` Override idle timeout for external import trim in milliseconds |
| `m2v-dontcare-store=0` | Enabled | `METAL2VULKAN_DONTCARE_STORE=0` | Disable `DONT_CARE` final-store elision |
| `m2v-over-directional=0` | Enabled | `METAL2VULKAN_OVER_DIRECTIONAL=0` | Disable directional copy skip on `Over` shadow textures |
| `m2v-over-seed-skip=0` | Enabled | `METAL2VULKAN_OVER_SEED_SKIP=0` | Disable `IOSurfaceGetSeed` + `SurfaceGenTable` upload skip |
| `m2v-mac-family=0` | Enabled | `METAL2VULKAN_MAC_FAMILY=0` | Disable Mac GPU family capability advertisement |
| `m2v-wait-sched-surface=0` | Enabled | `METAL2VULKAN_WAIT_SCHED_SURFACE=0` | Disable surface submission wait-for-scheduled sync |
| `m2v-msaa=1` | Disabled | `NATIVE_METAL_SINGLE_SAMPLE=0` | Enable multisampling (single-sample by default) |
| `m2v-honest-samples=1` | Disabled | `METAL2VULKAN_HONEST_SAMPLES=1` | Report only actually supported sample counts |
| `tu-bo-cache-trim=0` | Enabled | Unset `TU_DARWIN_BO_CACHE_IDLE_TRIM` | Disable Turnip large-BO dedup caching and idle eviction |
| `tu-bo-cache-tight=0` | Enabled `[Pending upstream]` | Adjust `TU_DARWIN_BO_CACHE_MAX_MB` and `TU_DARWIN_BO_CACHE_MAX_BO_MB` defaults | `[Pending upstream]` Revert tightened Turnip BO cache defaults on the integration branch (compositor `WindowServer`/`backboardd` `24/8 MiB`, other processes `4/2 MiB` back to upstream `48/16` and `16/8 MiB`; explicit numeric overrides win) |
| `tu-bo-cache-max-mb=N` | Unset (upstream `48`/`16`; integration `[Pending upstream]` compositor `24` / other `4`) | `TU_DARWIN_BO_CACHE_MAX_MB=N` | Explicitly override total Turnip BO cache cap in MiB (wins over `tu-bo-cache-tight`) |
| `tu-bo-cache-max-bo-mb=N` | Unset (upstream `16`/`8`; integration `[Pending upstream]` compositor `8` / other `2`) | `TU_DARWIN_BO_CACHE_MAX_BO_MB=N` | Explicitly override per-BO Turnip cache cap in MiB (wins over `tu-bo-cache-tight`) |
| `tu-linear-exact-h=0` | Enabled | `TU_EXPLICIT_LINEAR_EXACT_HEIGHT=0` | Disable exact-height layout for sampled linear textures (`OPT-C`) |
| `tu-rt-h=0` / `tu-linear-exact-h-rt=0` | Enabled | Unset `TU_EXPLICIT_LINEAR_EXACT_HEIGHT_RT` | Disable exact-height layout for `COLOR_ATTACHMENT` linear targets |
| `tu-autotune=0..4` | `profiled` | `TU_AUTOTUNE_ALGO` / `TU_AUTOTUNE_FLAGS` | `0` reverts to `bandwidth`; `2` = `profiled+tune_small`; `3` = `bandwidth+big_gmem`; `4` = `prefer_gmem` |
| `tu-cb=0` | Enabled | `tu_allow_concurrent_binning=false` | Disable A7xx concurrent binning |
| `tu-fbc=0` | Enabled | `tu_enable_fast_border_color_for_undefined_formats=false` | Disable hardware fast border color |
| `m2v-cmd-batch=1` | Disabled `[Pending upstream]` | `METAL2VULKAN_CMD_BATCH=1` | `[Pending upstream]` N1 experimental toggle: enable frontend POD render command batching and semantic dedup (currently held pending A/B) |
| `m2v-single-consumer=1` | Disabled `[Pending upstream]` | `METAL2VULKAN_SINGLE_CONSUMER=1` | `[Pending upstream]` N1 experimental toggle: enable single-consumer direct encode and inline submit |
| `m2v-async-pso=1` | Disabled `[Pending upstream]` | `METAL2VULKAN_ASYNC_PSO=1` | `[Pending upstream]` G1 experimental toggle: enable bounded-concurrency async pipeline state compilation |
| `m2v-caps-strict=1` | Disabled `[Pending upstream]` | `METAL2VULKAN_CAPS_STRICT=1` | `[Pending upstream]` G1 experimental toggle: enforce strict single-sample capability consistency |
| `m2v-pass-fusion-v2=1` | Disabled `[Pending upstream]` | `METAL2VULKAN_PASS_FUSION_V2=1` | `[Pending upstream]` N2 experimental toggle: enable extended intra-batch pass fusion |
| `m2v-desc-opt=1` | Disabled `[Pending upstream]` | `METAL2VULKAN_DESC_OPT=1` | `[Pending upstream]` N2 experimental toggle: enable Vulkan binding and push-constant optimizations |
| `tu-gmem-qual=1` | Disabled `[Pending upstream]` | `TU_DARWIN_GMEM_QUAL=1` | `[Pending upstream]` N2 experimental toggle: enable GMEM profiling qualification on large 2–4 draw passes (preserving `no_linear_height4_pad` guard) |
| `m2v-block-reuse=1` | Disabled `[Pending upstream]` | `METAL2VULKAN_BLOCK_REUSE=1` | `[Pending upstream]` N3 experimental toggle: enable fence-retired `m2v` memory block reuse |
| `m2v-block-reuse-cap-mb=N` | Compositor `32` / other `12` `[Pending upstream]` | `METAL2VULKAN_BLOCK_REUSE_CAP_MB=N` | `[Pending upstream]` Set `m2v` block reuse cap in MiB (compositor = `WindowServer`/`backboardd`) |
| `m2v-upload-ring=1` | Disabled `[Pending upstream]` | `METAL2VULKAN_UPLOAD_RING=1` | `[Pending upstream]` N3 experimental toggle: enable persistent per-CB upload ring |
| `m2v-upload-ring-kb=N` | Compositor `2048` / other `512` `[Pending upstream]` | `METAL2VULKAN_UPLOAD_RING_KB=N` | `[Pending upstream]` Set persistent per-CB upload ring size in KiB (compositor = `WindowServer`/`backboardd`) |
| `m2v-import-reuse=1` | Disabled `[Pending upstream]` | `TU_DARWIN_IMPORT_REUSE=1` (plus `TU_DARWIN_IMPORT_CACHE_*`) | `[Pending upstream]` N3 experimental toggle: enable Turnip external import BO/VA reuse (compares 17-member identity struct including `version`/`reserved`; compositor cap `48/8 MiB`, other `16/4 MiB`) |
| `m2v-pressure-poll=1` | Disabled `[Pending upstream]` | `METAL2VULKAN_PRESSURE_POLL=1` | `[Pending upstream]` N3 experimental toggle: enable low-free-RAM polling fallback for cache trimming |
| `tu-lazy-cache=1` | Disabled `[Pending upstream]` | `TU_DARWIN_LAZY_CACHE=1` | `[Pending upstream]` Turnip experimental toggle: defer imported shader cache uploads until first use |
| `tu-prime-raw=1` | Disabled `[Pending upstream]` | `TU_DARWIN_PRIME_ARCHIVE=1` | `[Pending upstream]` macOS `ShaderCacheWorker`-only experimental toggle: archive compiled Turnip shader objects during priming |
| `m2v-native-2d=1` | Disabled `[Pending upstream]` | `TU_DARWIN_NATIVE_2D=1` | `[Pending upstream]` N4.1 experimental toggle: enable Turnip co-located 2D BGRA8 native executor and per-queue submission arbiter |

## 3. `Adreno740` Kernel Driver Arguments

| Boot-Arg | Default | Effect |
| --- | --- | --- |
| `gpu-maint-scoped=0` | `1` (enabled) | Disable manifest-scoped cache maintenance (fall back to full table) |
| `gpu-maint-all=1` | `0` (disabled) | Force full-table cache maintenance, also disabling `gpu-maint-scoped` and `gpu-impw-seed-skip` |
| `gpu-impw-seed-skip=0..2` | `1` | Control submit-time CPU cache-flush skip policy for imported surfaces: `0` off, `1` skips `WorkSubmit` clean on eligible read-only entries, `2` extends skip to eligible write entries (`WorkComplete` `dc civac` is never skipped) |
| `gpu-import-coherent-exp=0..3` | `0` (disabled) `[Pending upstream]` | `[Pending upstream]` N3 experimental toggle: `1` shadow audit only, `2` guarded `WorkSubmit` clean skip on single-owner non-scanout writes with non-coherent PTEs preserved, `3` requested WB-IS entry (keeps writable imports non-coherent and retains guarded mode-2 maintenance until cross-VM and display ownership revocation is implemented; `[walk]` page-table cleans stay enabled) |
| `gpu-status-page=0` | Enabled | Disable read-only shared fence/status page (fall back to `GetStatus` traps) |
| `gpu-fence-wake=0` | Enabled | Disable hardware-IRQ-driven fence wakeup |
| `gpu-pool=0` | `1` (enabled) | Disable kernel memory-pool reuse |
| `gpu-dcvs-min=N` | Board default | Set minimum GPU OPP index; on SM8550-AB, `gpu-dcvs-min=8` corresponds to `680 MHz` |

## 4. `GopFramebuffer`, `DarwinBoot`, and Memory Arguments

| Boot-Arg | Default | Effect |
| --- | --- | --- |
| `vsync=N` | `60` (board may set `120`) | Set panel refresh rate in Hz (valid range `1..240`) |
| `gop-vsync-pll=0` | `1` (enabled) | Disable VSync PLL lock |
| `gop-latch-2stage=0` | `1` (enabled) | Disable 2-stage PLL `latchTimer` |
| `gop-timed-present=1` | `0` (disabled) | Enable timestamped presentation |
| `legacy-swap-time=0` | `1` (enabled) | Disable `kLegacySwapInfoTime` reporting |
| `legacy-frame-info=0` | `1` (enabled) | Disable `FrameInfo` callback reporting |
| `early-retire=0` | `1` (enabled) | Disable early-retire path |
| `ca-triple-buffer=1` | Board default (`UniXNU-sheng/board.toml`) | Enable CoreAnimation `CAMetalLayer` triple-buffering to avoid 3-frame display-queue stalls at 120 Hz (see [GPU_ARCHITECTURE_AND_ROADMAP.md](GPU_ARCHITECTURE_AND_ROADMAP.md) and [../reports/TestTodo.md](../reports/TestTodo.md)) |
| `ca-free-wakeup=1` | Board default (`UniXNU-sheng/board.toml`) | Wake CoreAnimation submit waiters promptly when a free buffer returns (see [GPU_ARCHITECTURE_AND_ROADMAP.md](GPU_ARCHITECTURE_AND_ROADMAP.md) and [../reports/TestTodo.md](../reports/TestTodo.md)) |
| `edge-prime-cpu=N` | `-1` (disabled) | Pin Edge high-priority prime core (`UniXNU-sheng/patches/xnu-12377/sheng-edge-prime-cpu.patch`; `sheng` SM8550-AB uses `edge-prime-cpu=7` for Cortex-X3, see [../reports/TestTodo.md](../reports/TestTodo.md)) |
| `edge-pe-spill=1` | `0` (disabled) | Enable Edge P/E cluster spill scheduling (`UniXNU-sheng/patches/xnu-12377/zzzzzzzzzzz-sheng-edge-matrix.patch`, see [../reports/TestTodo.md](../reports/TestTodo.md)) |
| `payload-disk-outside=0` | Enabled | Prevent `DarwinBoot` from relocating `DARWIN_INPUT_PAYLOAD_DISK` outside the low window |
| `outside-bs=0` | Enabled `[Pending upstream]` | `[Pending upstream]` Prevent `DarwinBoot` from reclaiming outside `BsCode`/`BsData`/`Loader` ranges |
| `outside-splash-tail=0` | Enabled `[Pending upstream]` | `[Pending upstream]` Prevent `DarwinBoot` from reclaiming splash tail memory past the active framebuffer guard |
| `outside-unused-pil=1` | `0` (disabled) `[Pending upstream]` | `[Pending upstream]` Experimental toggle: allow `DarwinBoot` to reclaim unused non-macOS PIL ranges (preserving `/reserved-memory` and `/memreserve/`; hardware-verified on `sheng` R3–R16, see [../reports/TestTodo.md](../reports/TestTodo.md) §1) |
| `ramblock-seed-prune=0` | Enabled `[Pending upstream]` | `[Pending upstream]` Prevent `RamBlock` from pruning shadowed Data seed pages after direct persistent overlay attach |
| `wifi-dma-mib=N` | `96` (`48..128`) `[Pending upstream]` | `[Pending upstream]` Tune WCN7850 Wi-Fi DMA window size (upstream default `128`; `128` restores previous default) |
| `diag-keep-staging=1` | `0` (disabled) `[Pending upstream]` | `[Pending upstream]` Keep ~`48–50 MiB` diagnostic export staging buffers after completion (released by default on success on the integration branch) |

## 5. Observation and Diagnostic Arguments

Disabled by default; use only for profiling or fault reproduction:

| Boot-Arg | Effect |
| --- | --- |
| `phase1-obs=1` | Enable lightweight observation rings (`GopFramebuffer` and `AdrenoMetal`) |
| `phase1-stamps=1` | Collect short-duration GPU timestamps alongside `phase1-obs=1` |
| `phase1-sh=1` | Capture cold-start shader compilation corpus alongside `phase1-obs=1` |
| `phase1-im-detail=1` | Log `IC3` shadow-copy details for copies `>256 KiB` |
| `m2v-cpu-prof=1` | Enable single-frame CPU recording breakdown profiling |
| `diag=1` | Enable full-stack diagnostic telemetry and export (adds overhead; do not use for formal FPS benchmarks) |
| `gpu-trace=1` | Enable GPU tracing and set `SHENG_GPU_TRACE` (adds overhead; do not use for formal FPS benchmarks) |

## 6. Proposed Switches for the Sustained 120 FPS Roadmap (`[Pending upstream]`)

The 15 proposed switches for sustained 120 FPS and ACK/QTI thermal, heterogeneous scheduling, fabric, and rendering fusion on `sheng` (all unimplemented proposals, proposed default `0`, omit or set `0` to restore baseline behavior) are tracked in [SHENG_120FPS_ROADMAP.md](../native-metal/SHENG_120FPS_ROADMAP.md#13-ack--qti-mechanism-fusion-and-proposed-switch-matrix) §1.3 and will be consolidated into this reference once implemented and queued for integration testing.
