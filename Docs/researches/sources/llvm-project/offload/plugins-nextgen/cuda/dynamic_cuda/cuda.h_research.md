# Research: sources/llvm-project/offload/plugins-nextgen/cuda/dynamic_cuda/cuda.h

## Purpose
This header declares the subset of the CUDA driver API required by the OpenMP CUDA plugin when building in dynamic `dlopen` mode. It avoids requiring CUDA toolkit headers while preserving the types, constants, enums, structs, and function prototypes used by the plugin.

## Important APIs/data structures
- Core handle types include `CUdevice`, `CUdeviceptr`, `CUmodule`, `CUcontext`, `CUfunction`, `CUstream`, `CUevent`, and `CUuuid`.
- Result codes include `CUDA_SUCCESS`, `CUDA_ERROR_INVALID_VALUE`, `CUDA_ERROR_NO_DEVICE`, `CUDA_ERROR_INVALID_HANDLE`, `CUDA_ERROR_NOT_FOUND`, `CUDA_ERROR_NOT_READY`, and `CUDA_ERROR_TOO_MANY_PEERS`.
- Device attributes enumerate many CUDA capability, memory, launch, and virtual-memory properties used for device queries.
- Memory-management structs include `CUmemLocation`, `CUmemAccessDesc`, and `CUmemAllocationProp`.
- Launch structs include `CUlaunchAttribute`, `CUlaunchAttributeValue`, and `CUlaunchConfig`.
- Function prototypes cover context/device APIs, module loading and symbol lookup, kernel launch, stream/event APIs, memory allocation/copy/fill/free, peer copy, occupancy, function parameter info, context limits, and virtual memory management.
- Macro aliases map selected API names to `_v2` names to match CUDA driver ABI naming.

## Control flow
This header has no runtime control flow. It supplies declarations that let CUDA plugin source compile against the dynamic shim. At link/runtime, `cuda.cpp` provides the function definitions and fills wrapper pointers from `libcuda.so`.

## Dependencies
The header only depends on standard `<cstddef>` and `<cstdint>`. It is intentionally local and minimal rather than including NVIDIA's `cuda.h`.

## Integration points
`cuda.cpp` includes this header and wraps each declared function needed by the plugin. `cuda/CMakeLists.txt` adds `dynamic_cuda` as an include directory in dlopen mode, making this header visible to `src/rtl.cpp` instead of CUDA toolkit headers.

## Risks
The declarations must match the CUDA driver ABI exactly for all platforms supported by this build path. Missing enum values, wrong struct layout, or mismatched prototypes can produce runtime corruption even if compilation succeeds. The header duplicates `CU_DEVICE_INVALID`, which is harmless but indicates manual ABI maintenance. Because it is a subset, new CUDA plugin calls must be added here and to `cuda.cpp` together.

## Test/build signals
Build tests should compile the CUDA plugin in dynamic mode without CUDA toolkit headers. ABI-sensitive tests should call representative functions from each group: device queries, module/function lookup, launch, stream/event, memory copy/allocation, peer access, context limits, occupancy, and virtual-memory APIs. Static review should compare declarations with the CUDA driver version targeted by `OFFLOAD_MIN_CUDA_VERSION`.
