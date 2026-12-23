### Taiyo Funanami — GPU Systems, Kernel Engineering & Deterministic Verification

Based in Japan. Focusing on low-level GPU kernel engineering, compiler/numerical debugging, and out-of-band mechanical verification across two non-datacenter stacks: **AMD RDNA4 (`gfx1201` / ROCm 7.2–7.14)** and **Windows 11 + NVIDIA Blackwell (`sm_120` / CUDA 13.3 / MSVC 19.51)**.

#### Selected Upstream Contributions (`kusuriya-labs/shelf`, MIT)
- **[PR #66 (Merged)](https://github.com/kusuriya-labs/shelf/pull/66):** AMDGPU ISA fix for LLVM-23 `StructurizeCFG` `exec_lo` lane-mask GPU hangs across 3 work-stealing HIP kernels (`c=1..32`, 0 hangs).
- **[PR #67 (Merged)](https://github.com/kusuriya-labs/shelf/pull/67):** Native Anthropic `/v1/messages` compatibility and `--api-key` authentication layer.
- **[PR #68 (Merged)](https://github.com/kusuriya-labs/shelf/pull/68):** Native C++/HIP GPU ViT encoder + BF16 WMMA bidirectional FlashAttention + 3D Interleaved M-RoPE + Base64-only SSRF defense (`400.3ms` CPU → `21.3ms` single-image [18.8×] / `341.4ms` 20-image batch [23.6×], `cos_global = 0.996918`).
- **[PR #69 (Merged)](https://github.com/kusuriya-labs/shelf/pull/69):** `spill=0` Wave32 register-shuffle FWHT-128 `rotate_prep` megakernel fusion (`vgpr=119`, `sgpr=66`, 11/11 static safety tests PASS).
- **[PR #77](https://github.com/kusuriya-labs/shelf/pull/77) / [PR #78](https://github.com/kusuriya-labs/shelf/pull/78) (Open):** Anthropic multimodal Base64 image input (41 tests OK) & ROCm 7.2 multi-GPU `rocSOLVER`/`cholesky_ex` race stabilization (`--resume`).

#### Hardware Instrumentation & Systems Work
- **Linux RDNA4 Node:** 2× AMD Radeon AI PRO R9700 (`gfx1201`, 64 GB VRAM, 121 GiB RAM, ROCm 7.2/7.14, Clang 23, `hwmon` power telemetry).
- **Windows Blackwell Node:** NVIDIA RTX 5090 (`sm_120`, 32 GB VRAM, CUDA 13.3, VS 2026 MSVC 19.51, NVML energy telemetry) — upstream fixes for PyTorch/CUDA precision promotion (`DeFormer`: -65% to -74% VRAM, 2.9–3.9× speedup, 0 SI-SDR loss) and Windows CUDA template linkage (`gsplat 1.5.3`: 38 MSVC `LNK2019` fixes).