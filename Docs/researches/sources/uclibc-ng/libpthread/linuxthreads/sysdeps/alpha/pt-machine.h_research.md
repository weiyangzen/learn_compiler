# Research: sources/uclibc-ng/libpthread/linuxthreads/sysdeps/alpha/pt-machine.h

## Purpose
Provides Alpha-specific LinuxThreads machine primitives for stack-frame discovery, memory barriers, thread-self setup, and atomic synchronization.

## Important APIs/Data Structures
Defines `CURRENT_STACK_FRAME`, `MEMORY_BARRIER`, `WRITE_MEMORY_BARRIER`, `THREAD_STACK_START_ADDRESS`, `THREAD_SELF`, `INIT_THREAD_SELF`, `HAS_COMPARE_AND_SWAP`, `FLOATING_STACKS`, and `ARCH_STACK_MAX_SIZE`. Implements or exposes `testandset` and `__compare_and_swap`.

## Control Flow
Inline assembly reads the stack pointer, uses PAL or load-locked/store-conditional style primitives for atomic operations, and records the current descriptor in architecture-specific storage for `THREAD_SELF`.

## Dependencies
Includes `<features.h>` and Alpha PAL headers selected for Linux or non-Linux environments. It depends on the LinuxThreads descriptor layout.

## Integration Points
Consumed by `spinlock.h`, `pthread.c`, and `manager.c` for lock operations, descriptor lookup, and stack allocation.

## Risks
Alpha memory ordering is weak, so barriers are essential. Stack start and maximum size constants must match the thread stack layout expected by manager allocation.

## Test/Build Signals
Build Alpha LinuxThreads, run lock contention and thread creation tests, and verify `THREAD_SELF` works for initial, manager, and created threads.
