# Research: sources/llvm-project/mlir/lib/ExecutionEngine/RocmRuntimeWrappers.cpp

## Purpose
This file implements C wrappers around HIP/ROCm for MLIR-generated GPU code. It exposes the generic `mgpu*` runtime ABI expected by MLIR lowering while delegating modules, kernels, streams, events, memory, and host registration to HIP APIs.

## Important APIs/data structures
The exported API includes `mgpuModuleLoad`, `mgpuModuleUnload`, `mgpuModuleGetFunction`, `mgpuLaunchKernel`, `mgpuLaunchKernelCooperative`, stream and event helpers, `mgpuMemAlloc`, `mgpuMemFree`, `mgpuMemcpy`, `mgpuMemset32`, `mgpuMemset16`, host registration helpers, memref device-pointer constructors, and `mgpuSetDefaultDevice`. It uses `StridedMemRefType` from `CRunnerUtils.h` for MLIR memref ABI interop. `HIP_REPORT_IF_ERROR` centralizes HIP error reporting to stderr.

## Control Flow
Module APIs load a HIP module from embedded data and resolve kernel functions by name. Launch APIs forward grid, block, shared-memory, stream, and packed argument data to HIP module launch calls. Stream and event routines are thin HIP wrappers. Host memref registration computes dense memref byte size from sizes and strides, asserts the memref is densely packed, and registers the underlying host address for HIP access.

## Dependencies
The file depends on `hip/hip_runtime.h`, `mlir/ExecutionEngine/CRunnerUtils.h`, and LLVM ADT helpers for `ArrayRef`. It also uses C++ standard numeric algorithms for dense stride computation.

## Integration Points
MLIR GPU-to-LLVM lowering can link these symbols for ROCm execution. The memref registration helpers support tests and examples that pass host buffers to device code before full data-transfer lowering is available. The device memref constructors produce MLIR-compatible one-dimensional descriptors whose pointers are HIP device aliases of registered host memory.

## Risks
`mgpuModuleLoadJIT` asserts false because HIP does not provide the expected JIT path. Cooperative launch rejects nonzero cluster dimensions because HIP lacks CUDA-style thread-block clusters. Error reporting logs failures but generally does not abort, so later code may observe null modules/functions or failed allocations. `defaultDevice` is thread-local but only directly used by `mgpuSetDefaultDevice`; `mgpuMemGetDevicePointer` hard-codes `hipSetDevice(0)`, which can conflict with selected devices.

## Test/build signals
Build success requires HIP headers/libraries and MLIR runner utilities. Runtime coverage should include module loading, kernel launch, stream/event synchronization, async copies, host memref registration with dense stride checks, and behavior after `mgpuSetDefaultDevice`. Tests should avoid `mgpuModuleLoadJIT` except to assert it is unavailable.
