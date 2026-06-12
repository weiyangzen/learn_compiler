# Research: sources/llvm-project/offload/include/Shared/RefCnt.h

## Purpose
This header provides a small reusable atomic reference-count helper for offload runtime objects.

## Important APIs and Data Structures
`llvm::omp::target::RefCountTy<Ty, MemoryOrder>` stores `std::atomic<Ty> Refs` and exposes `increase`, `decrease`, and `get`. It defaults to `uint32_t` and relaxed memory ordering.

## Control Flow
Counts start at zero. `increase` atomically adds an amount. `decrease` atomically subtracts an amount, asserts the previous count was sufficient, and returns true when the count reaches zero. The destructor asserts that the count is zero.

## Dependencies
It depends on C++ atomics, assertions, limits, and memory headers.

## Integration Points
Runtime classes that need thread-safe lifetime or usage tracking can inherit from or contain `RefCountTy`.

## Risks
The default relaxed ordering is not sufficient for ownership transfer that needs synchronization unless users override the memory order. Destruction with nonzero references asserts, so shutdown ordering must be correct.

## Test and Build Signals
Threaded lifetime tests and debug/assert builds should catch invalid decrements or leaked references.
