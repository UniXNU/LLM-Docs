# Docs Index

> **Language**: [简体中文](../README.md) | English

This repository stores development guides, architecture roadmaps, boot-arg references, verification reports, source audits, and native driver design plans for the `sheng` graphics and display stack.

> [!IMPORTANT]
> Any PR to `UniXNU` touching the GPU or display stack must stay in `Draft` (never marked `Ready for Review`) until self-tested and passed by an Agent or human developer, and must update progress in this repository with cross-links between the code PR and the `LLM-Docs` PR. Read [CONTRIBUTING.md](CONTRIBUTING.md) before starting work or opening a PR (covers the PR `Draft` gate, pre-work search, file ownership, evidence separation, negative-result recording, sanitization, and pre-submission checks).

## `m2v/` — `metal2vulkan` / `AdrenoMetal` / `Turnip` / `Adreno740` / `GopFramebuffer`

- [m2v/GPU_DEVELOPMENT_GUIDE.md](m2v/GPU_DEVELOPMENT_GUIDE.md): Performance analysis, 8 GiB memory governance, second-pass source review focus areas, cross-platform build checks, multi-repo merge order, and common troubleshooting
- [m2v/GPU_ARCHITECTURE_AND_ROADMAP.md](m2v/GPU_ARCHITECTURE_AND_ROADMAP.md): P0–P3 and Phase 2 optimization roadmap, gating methodology, C2 `CAMetalLayer` 3-frame stall root cause, 3-stage direct-scanout pipeline, `3D-0` / `P0-B1`, and system-wide 120 Hz unlock
- [m2v/NATIVE_HOTPATH_ROADMAP.md](m2v/NATIVE_HOTPATH_ROADMAP.md): `m2v` pipeline high-ROI incremental native-ization roadmap (N0–N4): cold/hot split, frontend POD batched FFI, pass fusion/GMEM, BO reuse, and in-Turnip native 2D executor contracts
- [m2v/GPU_BOOT_ARGS_REFERENCE.md](m2v/GPU_BOOT_ARGS_REFERENCE.md): Complete boot-arg and fallback reference for `AdrenoMetal`, `Adreno740`, `GopFramebuffer`, `DarwinBoot`, memory, D/S, and N1–N4 experimental toggles
- [m2v/M2V_GPU_REPORT_2026-11-29.md](m2v/M2V_GPU_REPORT_2026-11-29.md): Consolidated report covering M1–M5.2 GPU 120 Hz optimization, M5–M8 targeted fixes, post-`m52` increments, and the 7-repo upstream merge
- [m2v/GPU_SOURCE_AUDIT_2026-11-29.md](m2v/GPU_SOURCE_AUDIT_2026-11-29.md): Pre-merge source audit across 7 repositories and Chrome 158 TestUFO sparse-sampling pixel-coordinate proof
- [m2v/TODO_TRACKER.md](m2v/TODO_TRACKER.md): Progress tracker for M1–M9, Phase 4 N0–N4 incremental native-ization, boot memory reclamation, and pending hardware checks
- [m2v/UKE_GENSHIN_UPSTREAM_REVIEW.md](m2v/UKE_GENSHIN_UPSTREAM_REVIEW.md): Uke Genshin Impact upstream review — dependencies, verification, and publication gates for correctness fixes, copy optimization, and experimental split-DS paths

## `native-metal/` — Native `Metal → Adreno 740` Long-Term Architecture

- [native-metal/README.md](native-metal/README.md): Measured Adreno 740 hardware baseline and ceilings, BusyBox + Rust + C++ PM4 architecture split, 7 engineering contracts, Milestone 0 / Phase 1–6 roadmap, and 3-tier 120 Hz acceptance criteria
- [native-metal/TODO_TRACKER.md](native-metal/TODO_TRACKER.md): `NativeMetal` macOS 27.3 desktop rendering progress, `UniXNU/NativeMetal` PR merge log, confirmed negative results, and Phase 5/6 performance TODOs
- [native-metal/SHENG_120FPS_ROADMAP.md](native-metal/SHENG_120FPS_ROADMAP.md): Sustained 120 FPS Minecraft and ACK/QTI thermal, heterogeneous scheduling, fabric/GMEM/submission fusion roadmap and qualification gates
- [native-metal/MACOS_METAL_BUNDLE_CONTRACT.md](native-metal/MACOS_METAL_BUNDLE_CONTRACT.md): macOS 27.3 `arm64e` standalone Metal Bundle discovery and signing contract, private SPI list, kernel ABI, Vulkan-free shader compilation chain, and Rust PAC symbol remapping
- [native-metal/M2V_REFERENCE_BASELINE.md](native-metal/M2V_REFERENCE_BASELINE.md): Measured `m2v` performance, CPU breakdown, memory/BO, app compatibility, and 120 Hz system pitfall reference baseline for NativeGPU development
- [native-metal/NATIVE_METAL_BRINGUP_REPORT_2026-11-30.md](native-metal/NATIVE_METAL_BRINGUP_REPORT_2026-11-30.md): `NativeAdrenoMetalV2` `bot-debug` bringup and `nm01–nm04a` 120 Hz optimization report, code-review closure, and local CDC video recording usage

## `reports/` — On-Device Verification and Integration Checklists

- [reports/SHENG_MC120_OPTIMIZATION_REPORT.md](reports/SHENG_MC120_OPTIMIZATION_REPORT.md): `sheng` Minecraft 100–120 FPS full-stack optimization and R1–R12 verification report (R16→R12 static/3K/authentic `5.6 m/s` dynamic progression, 4-repo locally verified SHAs, ACK/mainline mechanism summary, added rollback switches, and safety invariants)
- [reports/TestTodo.md](reports/TestTodo.md): `sheng` 8 GiB NativeGPU R1–R16 on-device verification and optimization checklist (boot memory reclamation, system memory reduction, ShaderCache gate, 120 Hz/Chrome liquid-glass, and Minecraft)
- [reports/2PRs_TodoList.md](reports/2PRs_TodoList.md): Per-group verification and upstream merge checklist for the 28 locally integrated PRs (baseline 2026-12-02)
