# Research: sources/llvm-project/openmp/device/include/Allocator.h

## Purpose
This header declares the OpenMP device runtime allocation interface and C ABI `malloc`/`free` hooks used by runtime code on GPU targets.

## Important APIs/Data Structures
It defines `ompx::allocator::ALIGNMENT` as 16 and declares `allocator::alloc(uint64_t Size)` and `allocator::free(void *Ptr)`. `alloc` carries GNU allocation attributes for size, alignment, and malloc-like behavior. It also declares extern "C" `malloc(size_t)` and `free(void *)`.

## Control Flow
There is no implementation control flow in the header. It establishes declarations implemented in `device/src/Allocator.cpp`.

## Dependencies
It includes `DeviceTypes.h` for fixed-width/device type support and `size_t`.

## Integration Points
Used by state, tasking, misc allocation APIs, and fallback libc hooks. The C `malloc`/`free` declarations let runtime code call platform or weak fallback allocators.

## Risks
The 16-byte alignment contract must match implementation and generated code assumptions. Incorrect allocator replacement can violate the annotated alignment.

## Test/Build Signals
Compile-time signal is successful inclusion in freestanding GPU builds. Runtime signals are allocation success and correct alignment in device runtime tests.
