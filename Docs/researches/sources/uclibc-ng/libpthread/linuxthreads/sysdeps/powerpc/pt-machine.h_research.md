# Research: sources/uclibc-ng/libpthread/linuxthreads/sysdeps/powerpc/pt-machine.h

## Purpose
Provides PowerPC LinuxThreads descriptor register access, memory barriers, stack-frame discovery, and release-semantic CAS.

## Important APIs/Data Structures
Defines `MEMORY_BARRIER`, `CURRENT_STACK_FRAME`, register-backed `THREAD_SELF`, `INIT_THREAD_SELF`, `HAS_COMPARE_AND_SWAP_WITH_RELEASE_SEMANTICS`, `IMPLEMENT_TAS_WITH_CAS`, `__compare_and_swap`, and release CAS.

## Control Flow
The current descriptor is stored in a register variable. Atomic operations use PowerPC reservation instructions, with `sync` barriers for memory ordering and release semantics.

## Dependencies
Includes `<features.h>` and depends on PowerPC ABI/register conventions and assembler support.

## Integration Points
`pthread.c` initializes `THREAD_SELF`; `spinlock.h` implements `testandset` with CAS and uses release CAS for unlock paths.

## Risks
Register-backed `THREAD_SELF` must not conflict with compiler allocation. PowerPC memory ordering requires correct barrier placement around lock acquisition/release.

## Test/Build Signals
PowerPC builds should test descriptor access, create/join, cancellation, and heavy mutex/semaphore/rwlock contention.
