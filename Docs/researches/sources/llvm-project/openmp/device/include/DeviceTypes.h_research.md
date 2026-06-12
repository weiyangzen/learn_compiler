# Research: sources/llvm-project/openmp/device/include/DeviceTypes.h

## Purpose
This header defines core OpenMP device runtime types, address-space aliases, schedule/allocator enums, task descriptors, function pointer types, and OpenMP ABI-compatible structures.

## Important APIs/Data Structures
Important definitions include `Private`, `Constant`, `Local`, `Global` address-space aliases; `omp_proc_bind_t`, `omp_sched_t`, `kmp_sched_t` with modifier macros; `TaskDescriptorTy`; `LaneMaskTy`; `IdentTy`; `FnPtrTy`; `ParallelRegionFnTy`; `CriticalNameTy`; `omp_lock_t`; reduction callback types; allocator/memspace handles; and `omp_access_t`.

## Control Flow
There is no executable flow. The scheduling macros strip and inspect monotonic/nonmonotonic bits from `kmp_sched_t`.

## Dependencies
It includes `gpuintrin.h`, `stddef.h`, and `stdint.h`. Several aliases rely on Clang GPU address-space annotations and SPIR-V-specific function pointer address space handling.

## Integration Points
Almost every device runtime header/source includes this file. It is the ABI bridge between compiler-emitted OpenMP runtime calls and the device runtime implementation.

## Risks
ABI drift from host-side `kmp.h`, `omp.h`, or compiler code generation would break runtime calls. The `Global` alias currently maps to `__gpu_local`, which must match the compiler/runtime address-space model.

## Test/Build Signals
Compilation across NVPTX/AMDGPU/SPIR-V validates address-space and enum usage. Runtime signals appear in scheduling, locking, tasking, and reduction behavior.
