# Research: sources/uclibc-ng/libpthread/linuxthreads/sysdeps/ia64/pt-machine.h

## Purpose
Provides IA-64 LinuxThreads machine primitives, including separate register-stack support, descriptor access, memory barriers, and release-aware CAS.

## Important APIs/Data Structures
Declares `__clone2`, defines `NEED_SEPARATE_REGISTER_STACK`, `FLOATING_STACKS`, `ARCH_STACK_MAX_SIZE`, `CURRENT_STACK_FRAME`, `THREAD_SELF`, `INIT_THREAD_SELF`, `THREAD_GETMEM`, `THREAD_SETMEM`, `MEMORY_BARRIER`, `HAS_COMPARE_AND_SWAP_WITH_RELEASE_SEMANTICS`, `__compare_and_swap`, release CAS, `testandset`, and `BUSY_WAIT_NOP`.

## Control Flow
Uses IA-64 intrinsics for synchronization and a register-backed `__thread_self` descriptor pointer. `__clone2` is exposed for thread creation with explicit stack base/size.

## Dependencies
Includes `<features.h>`, `<ia64intrin.h>`, and `<sys/types.h>`. Depends on IA-64 ABI specifics, including register-stack behavior.

## Integration Points
`pthread.c` and `manager.c` use `__clone2` for manager and worker creation. `spinlock.h` selects release-semantic CAS paths from this header.

## Risks
IA-64 has distinct memory ordering and stack semantics. Incorrect clone stack sizing or release barriers can break startup or lock handoff.

## Test/Build Signals
IA-64 builds should cover thread creation through `__clone2`, TLS/thread-self access, lock contention, and timed waits.
