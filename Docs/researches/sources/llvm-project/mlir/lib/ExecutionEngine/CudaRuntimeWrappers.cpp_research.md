# Research: sources/llvm-project/mlir/lib/ExecutionEngine/CudaRuntimeWrappers.cpp

## Purpose
This file implements C ABI wrappers around CUDA Driver API, CUDA 12 tensor-map launch features, cuSPARSE, and optional cuSPARSELt so MLIR-generated/JIT code can call GPU runtime functionality through stable exported symbols.

## Important APIs/data structures
- CUDA module/kernel APIs include `mgpuModuleLoad`, `mgpuModuleLoadJIT`, `mgpuModuleUnload`, `mgpuModuleGetFunction`, `mgpuLaunchKernel`, `mgpuLaunchKernelCooperative`, and `mgpuLaunchClusterKernel`.
- Stream/event/memory APIs include `mgpuStreamCreate`, destroy/synchronize/wait, event create/destroy/record/synchronize, `mgpuMemAlloc`, `mgpuMemFree`, `mgpuMemcpy`, `mgpuMemset32`, `mgpuMemset16`, host register/unregister helpers, and `mgpuSetDefaultDevice`.
- Tensor-map APIs include `mgpuTensorMapEncodeTiled`, `mgpuGetMemRefDataAndShape`, and `mgpuTensorMapEncodeTiledMemref` under CUDA 12+.
- cuSPARSE APIs create/destroy dense and sparse descriptors and run SpMV, SpMM, SDDMM, SpGEMM, size queries, and pointer updates.
- cuSPARSELt structures wrap descriptor data, algorithm selection, plans, and value pointers for structured sparse matmul.
- `ScopedContext` retains the primary context for the thread-local default device and pushes/pops it around operations needing context.

## Control Flow
Wrappers generally establish a `ScopedContext`, call one CUDA/cuSPARSE function, and report errors to `stderr` without throwing. Kernel launches optionally check requested dynamic shared memory against the device maximum and set the max dynamic shared memory attribute. CUDA 12 cooperative/cluster launches populate `CUlaunchConfig` and launch attributes before calling `cuLaunchKernelEx`. Tensor-map memref encoding reverses MLIR memref dimensions into CUDA global dimensions/strides, creates a host `CUtensorMap`, allocates device storage, and copies the descriptor to the device.

cuSPARSE support requires explicit environment creation/destruction. Descriptor wrappers reinterpret opaque pointers, choose row-major defaults, compute alpha/beta constants based on CUDA data type, and expose separate buffer-size and execution phases. cuSPARSELt support initializes a global handle, creates dense/sparse descriptors in caller-provided storage, optionally prunes/checks 2:4 sparsity, reports workspace/compressed sizes, compresses A, runs matmul, and destroys associated sparse plan/descriptor pieces.

## Dependencies
The file depends on CUDA Driver API headers, CUDA half/bfloat headers, `CRunnerUtils.h` memref descriptors, and optional cuSPARSE/cuSPARSELt headers controlled by compile definitions. It is built by the `mlir_cuda_runtime` target when `MLIR_ENABLE_CUDA_RUNNER` is enabled.

## Integration Points
Lowered MLIR GPU code resolves these `mgpu*` symbols through the CUDA runtime wrapper shared library. The wrappers match MLIR index-friendly `intptr_t` launch dimensions and memref descriptor layouts used by generated host code. Optional sparse dialect/runtime lowering can call the cuSPARSE/cuSPARSELt surfaces.

## Risks
Many functions only report errors and continue returning possibly null or invalid handles. `defaultDevice` is thread-local, while the retained primary context is a function-local static initialized for the first default device, so changing devices after initialization needs careful scrutiny. Tensor-map shape/stride reversal assumes supported ranks 1 through 5 and a hard-coded data-type-to-byte-size table. cuSPARSELt wrapper structs assert exact handle sizes, making them toolkit-version-sensitive. Sparse environment creation/destruction must be called in a thread-safe order by clients. Several APIs ignore stream parameters where the underlying descriptor creation is synchronous.

## Test/build signals
Build signals include CUDA toolkit discovery, libcuda linking, optional cuSPARSE/cuSPARSELt compile definitions, and C++14 target settings. Runtime tests should cover module load/JIT diagnostics, normal and shared-memory kernel launch, stream/event lifecycle, device memory and host registration, CUDA 12 cluster/TMA paths, sparse descriptor lifecycles, buffer-size/execution pairs, and failure diagnostics with `MLIR_CUDA_DEBUG`.
