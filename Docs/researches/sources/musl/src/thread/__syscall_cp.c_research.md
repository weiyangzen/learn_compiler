# Research: sources/musl/src/thread/__syscall_cp.c

## Purpose

implements cancellation-point syscall dispatch and cancellation handling around __cp_begin/__cp_end regions.

## Important APIs/Data Structures

Exported or file-local functions visible in this source include: `sccp()`, `__syscall_cp_c()`.

## Control Flow

The code coordinates atomic state, futex waits/wakes, thread-pointer/TLS state, or cancellation boundaries. Blocking paths spin briefly where appropriate, publish waiter state, sleep through futex/syscall helpers, and clean up counters or cancellation state on return.

## Dependencies

Included headers: `"pthread_impl.h"`, `"syscall.h"`.

Runtime/library helpers referenced include: `syscall`, `__syscall`, `__syscall_cp`.

Behavior depends on cancellation-point syscall handling, weak aliases for public or compatibility symbols, hidden internal ABI symbols.

## Integration Points

Symbols such as `sccp`, `__syscall_cp_c` integrate this file with musl pthread/runtime internals, TLS setup, cancellation points, futex synchronization, and architecture thread startup.

## Risks

- Kernel ABI argument order, structure size, and errno mapping must stay correct for supported architectures and time-size variants.

- Cancellation, futex wait/wake ordering, and TLS/thread-pointer setup can deadlock or corrupt thread-local state if memory ordering is changed casually.

## Test/Build Signals

- Build signal: `sources/musl/src/thread/__syscall_cp.c` should compile or assemble for its target configuration with the included headers and expected musl internal declarations.

- Runtime signal: thread tests cover TLS access, clone startup, cancellation points, futex wakeups/timeouts, lock contention, and self-unmap exit paths.
