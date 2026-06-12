# Research: sources/uclibc-ng/libpthread/linuxthreads/sysdeps/frv/pt-machine.h

## Purpose
Provides FR-V thread pointer, stack, barrier, and atomic test-and-set support for LinuxThreads.

## Important APIs/Data Structures
Defines `testandset`, `FLOATING_STACKS`, `ARCH_STACK_MAX_SIZE`, `MEMORY_BARRIER`, `WRITE_MEMORY_BARRIER`, register-backed `THREAD_SELF`, `INIT_THREAD_SELF`, and `CURRENT_STACK_FRAME`.

## Control Flow
The current descriptor is kept in register `gr29`. Barriers use `membar`, and stack-frame access reads the stack pointer for stack calculations.

## Dependencies
Depends on `<features.h>`, FR-V register conventions, and an external `__stacksize` symbol for maximum stack sizing.

## Integration Points
`pthread.c` initializes the descriptor register, while `manager.c` respects floating stack limits. Locks rely on the atomic test-and-set operation.

## Risks
Register reservation must match compiler ABI. If `THREAD_SELF` is clobbered, every descriptor access is wrong.

## Test/Build Signals
FR-V builds should verify register-backed `pthread_self`, thread creation, fork reset, and lock contention.
