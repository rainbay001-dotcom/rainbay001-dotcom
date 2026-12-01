### Computer Systems & Accelerator Engineer

Working across the full vertical stack: accelerator microarchitecture and bit-exact simulation, low-precision numerics (`FP8`/`BF8`/`FP6`/`FP4`), GPU/NPU kernel performance and profiling, Linux kernel / RDMA fabrics, and LLM inference systems.

---

### Selected Upstream Contributions

#### AMD ROCm — [`ROCm/rocm-systems`](https://github.com/ROCm/rocm-systems) (`rocjitsu` GPU Simulator)
Hardware-calibrated, bit-exact execution models for **MI300X (`gfx942`)** and **MI350X (`gfx950`)** matrix, vector, and conversion pipelines:

- **gfx950 (CDNA4 / MI350X) Matrix & Microscaling Numerics**
  - `f8f6f4` and `scale_f8f6f4` MFMA exact mode — [#16880](https://github.com/ROCm/rocm-systems/pull/16880) *(merged)*
  - FP32/FP64 dense MFMA and mixed `DOT2` calibration — [#16991](https://github.com/ROCm/rocm-systems/pull/16991) *(merged)*
  - `FP8`/`BF8`/`BF16`/`F16` conversions and `I8` MFMA saturation — [#16738](https://github.com/ROCm/rocm-systems/pull/16738) *(merged)*
  - Bit-exact `v_cvt_scalef32_*` conversions — [#16739](https://github.com/ROCm/rocm-systems/pull/16739) *(merged)*
  - Bit-exact selection, conversions, and FP64 — [#16740](https://github.com/ROCm/rocm-systems/pull/16740) *(merged)*
  - BF16 `DOT2` and F16/BF16/FP8 MFMA & SMFMAC exact modes — [#16882](https://github.com/ROCm/rocm-systems/pull/16882) *(open)*
- **gfx950 VALU & SFU**
  - VALU FP arithmetic, packed FP, and unary math — [#16890](https://github.com/ROCm/rocm-systems/pull/16890) *(merged)*
  - SFU transcendentals, FP64 `rcp`/`rsq`/`sqrt`, and division helpers — [#16887](https://github.com/ROCm/rocm-systems/pull/16887) *(merged)*
- **gfx942 (CDNA3 / MI300X)**
  - Low-precision MFMA rounding calibrated against MI300X silicon — [#14809](https://github.com/ROCm/rocm-systems/pull/14809) *(merged)*
  - Bit-exact sparse MFMA — [#16632](https://github.com/ROCm/rocm-systems/pull/16632) *(merged)*
  - `FP16_OVFL` in exact MFMA and SMFMAC — [#16641](https://github.com/ROCm/rocm-systems/pull/16641) *(merged)*
  - Bit-exact conversions, `PACK`, `PKACCUM`, and FP64 — [#16642](https://github.com/ROCm/rocm-systems/pull/16642) *(merged)*
  - Source-lane controls in exact MFMA — [#16945](https://github.com/ROCm/rocm-systems/pull/16945) *(open)*

#### Microsoft — [`microsoft/MMA-Sim`](https://github.com/microsoft/MMA-Sim)
- Fixed dropped `Inf`/`NaN` accumulators in `gtr_fdpa` on CDNA3 BF8, grounded in MI300X hardware measurements — [PR #25](https://github.com/microsoft/MMA-Sim/pull/25) *(merged)*, [Issue #24](https://github.com/microsoft/MMA-Sim/issues/24)

#### Google Coral NPU — [`google-coral/coralnpu`](https://github.com/google-coral/coralnpu)
- Hardware/RTL root-cause analysis on vector execution and CSR logic:
  - Vector-register retirement ROB deadlock (16-entry stall) — [Issue #114](https://github.com/google-coral/coralnpu/issues/114) *(resolved)*
  - Hardcoded 4-bit tile part-selects in `zvt_ctrl.sv` blocking `NUM_ACC` parameterization — [Issue #116](https://github.com/google-coral/coralnpu/issues/116) *(resolved)*
  - `mtype` CSR (`0xC23`) hardware hang investigation — [Issue #117](https://github.com/google-coral/coralnpu/issues/117)

#### Google Protocol Buffers — [`protocolbuffers/protobuf`](https://github.com/protocolbuffers/protobuf)
- Packed varint parsing optimization on GCC/aarch64 using `ALWAYS_INLINE` and NEON — [PR #31883](https://github.com/protocolbuffers/protobuf/pull/31883) *(open)*

---

### Core Areas

- **Accelerator Architecture & Simulation:** GPU/NPU microarchitecture, bit-exact ISA & numerical modeling, RTL/FPGA bring-up and verification
- **Kernels & Low-Precision Performance:** Matrix/vector kernel optimization (Triton/CUDA/SIMD), OCP MXFP & IEEE-754 edge cases, hardware roofline profiling
- **OS, Memory & Fabrics:** Linux kernel internals, memory tiering/reclaim, RDMA & collective communication
- **LLM Inference Systems:** KV-cache/bandwidth modeling, continuous batching, tail-latency SLOs, and agentic runtime performance
