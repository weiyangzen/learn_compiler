# Research: sources/musl/src/thread/__timedwait.c

## Purpose

implements timed futex wait helpers used by synchronization primitives.

## Important APIs/Data Structures

Exported or file-local functions visible in this source include: `__futex4_cp()`, `__timedwait_cp()`, `__timedwait()`, `__eintr_valid_flag()`.

Important macros/constants in this file include: `IS32BIT`, `CLAMP`.

Kernel-facing API names referenced in the implementation include: `SYS_futex_time64`, `SYS_futex`.

## Control Flow

The code coordinates atomic state, futex waits/wakes, thread-pointer/TLS state, or cancellation boundaries. Blocking paths spin briefly where appropriate, publish waiter state, sleep through futex/syscall helpers, and clean up counters or cancellation state on return.

## Dependencies

Included headers: `<pthread.h>`, `<time.h>`, `<errno.h>`, `"futex.h"`, `"syscall.h"`, `"pthread_impl.h"`.

Runtime/library helpers referenced include: `syscall`, `__syscall_cp`, `sigaction`.

Kernel ABI dependencies include: `SYS_futex_time64`, `SYS_futex`.

Behavior depends on futex wait/wake behavior, cancellation-point syscall handling, weak aliases for public or compatibility symbols, conditional compilation paths, errno/error propagation.

## Integration Points

Symbols such as `__futex4_cp`, `__timedwait_cp`, `__timedwait`, `__eintr_valid_flag` integrate this file with musl pthread/runtime internals, TLS setup, cancellation points, futex synchronization, and architecture thread startup.

## Risks

- Kernel ABI argument order, structure size, and errno mapping must stay correct for supported architectures and time-size variants.

- Cancellation, futex wait/wake ordering, and TLS/thread-pointer setup can deadlock or corrupt thread-local state if memory ordering is changed casually.

## Test/Build Signals

- Build signal: `sources/musl/src/thread/__timedwait.c` should compile or assemble for its target configuration with the included headers and expected musl internal declarations.

- Runtime signal: thread tests cover TLS access, clone startup, cancellation points, futex wakeups/timeouts, lock contention, and self-unmap exit paths.
