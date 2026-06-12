# Research: sources/llvm-project/openmp/device/src/Allocator.cpp

## Purpose
This file implements the OpenMP device runtime allocator abstraction and weak C `malloc`/`free` fallbacks for GPU builds that lack device libc allocation support.

## Important APIs/Data Structures
It defines a 1 MiB aligned static `Memory` buffer, `BumpAllocatorTy` with atomic `Offset`, weak AMDGPU/SPIR-V `malloc`/`free` definitions when `OMPTARGET_HAS_LIBC` is absent, and implementations of `ompx::allocator::alloc` and `allocator::free`.

## Control Flow
For AMDGPU without libc, `allocator::alloc` uses the bump allocator: align the request, atomically reserve bytes, trap on overflow, and return an address inside `Memory`; `free` is a no-op. Other configurations forward to external `::malloc` and `::free`.

## Dependencies
It includes shared environment and device allocator/configuration/type/utility/mapping/synchronization headers. The bump allocator depends on `utils::alignUp` and scoped atomic add.

## Integration Points
State, tasking, dynamic scheduling, and OpenMP allocation APIs call `allocator::alloc/free`. Weak `malloc/free` allow compiler/runtime code expecting C allocation symbols to link on targets without libc.

## Risks
The fallback allocator is finite and non-freeing, so allocation-heavy kernels can trap or leak for the kernel duration. It is only selected for specific target/libc configurations.

## Test/Build Signals
Successful GPU runtime linking indicates allocation symbols are available. Runtime allocation failures manifest as traps or null-pointer debug messages from higher layers.
