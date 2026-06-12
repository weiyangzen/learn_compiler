# Research: sources/llvm-project/mlir/test/Examples/NVGPU/Ch3.py

Purpose
Chapter 3 demonstrates a 128x128x64 f16 GEMM using Hopper TMA loads and warpgroup MMA.

Important APIs/data structures
It defines `tma_load`, uses `TMA`, `Mbarriers`, `WGMMAMatrix`, `WGMMAType`, dynamic shared memory, `nvgpu.warpgroup.mma`, and `nvgpu.warpgroup.mma.store`.

Control flow
The MLIR function allocates/copies matrices, creates swizzled TMA descriptors, launches one CTA with 128 threads, initializes and prefetches descriptors, loads A and two B tiles into shared memory, waits on the mbarrier, constructs WGMMA descriptors, computes `D += A @ B`, stores the accumulator to global memory, copies the result back, and verifies with NumPy.

Dependencies
It depends on MLIR Python NVGPU/GPU/memref/SCF bindings, NumPy, CUDA runtime, and NVDSL helpers.

Integration points
The file ties high-level Python helper classes to concrete NVGPU Hopper operations in the generated IR.

Risks
Shared memory sizing and B tile layout must match WGMMA descriptor expectations. Runtime mode requires SM90 support.

Test/build signals
`FileCheck` expects `PASS` or IR with TMA descriptor creation, mbarrier operations, `warpgroup.generate.descriptor`, `warpgroup.mma`, and accumulator store.
