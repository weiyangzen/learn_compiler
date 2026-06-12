# Research: sources/musl/src/thread/__lock.c

## Purpose

implements musl internal lock acquisition/release with spin, futex wait, and wake behavior.

## Important APIs/Data Structures

Exported or file-local functions visible in this source include: `__lock()`, `__unlock()`.

## Control Flow

The code coordinates atomic state, futex waits/wakes, thread-pointer/TLS state, or cancellation boundaries. Blocking paths spin briefly where appropriate, publish waiter state, sleep through futex/syscall helpers, and clean up counters or cancellation state on return.

## Dependencies

Included headers: `"pthread_impl.h"`.

Behavior depends on futex wait/wake behavior.

## Integration Points

Symbols such as `__lock`, `__unlock` integrate this file with musl pthread/runtime internals, TLS setup, cancellation points, futex synchronization, and architecture thread startup.

## Risks

- Kernel ABI argument order, structure size, and errno mapping must stay correct for supported architectures and time-size variants.

- Cancellation, futex wait/wake ordering, and TLS/thread-pointer setup can deadlock or corrupt thread-local state if memory ordering is changed casually.

## Test/Build Signals

- Build signal: `sources/musl/src/thread/__lock.c` should compile or assemble for its target configuration with the included headers and expected musl internal declarations.

- Runtime signal: thread tests cover TLS access, clone startup, cancellation points, futex wakeups/timeouts, lock contention, and self-unmap exit paths.
