# Research: sources/uclibc-ng/libpthread/linuxthreads/sysdeps/arc/pt-machine.h

## Purpose
Supplies ARC-specific low-level pthread machine helpers.

## Important APIs/Data Structures
Declares/defines `testandset`, `__compare_and_swap`, and `CURRENT_STACK_FRAME`. Uses `PT_EI` to control inline or external emission.

## Control Flow
Atomic operations are implemented with architecture-specific assembly or compiler-visible helpers, while `CURRENT_STACK_FRAME` reads the current stack pointer for descriptor discovery.

## Dependencies
Includes `<features.h>` and relies on the build selecting this header as `<pt-machine.h>`.

## Integration Points
Used by `spinlock.h` for fastlock primitives and by `pthread.c` when no direct `THREAD_SELF` register exists.

## Risks
If the stack pointer expression is wrong, `thread_self` can select the wrong descriptor. CAS/test-and-set semantics must match the expectations of `spinlock.c`.

## Test/Build Signals
ARC builds should link CAS/testandset symbols and pass thread create, mutex, and semaphore contention tests.
