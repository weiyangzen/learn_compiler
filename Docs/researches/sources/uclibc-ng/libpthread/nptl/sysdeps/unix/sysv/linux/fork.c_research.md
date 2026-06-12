# Research: sources/uclibc-ng/libpthread/nptl/sysdeps/unix/sysv/linux/fork.c

## Purpose
- Shared Linux NPTL `fork` implementation used by architecture adapters that define `ARCH_FORK()`.

## Important APIs/Data Structures
- Defines `fork`, hidden libc definition, global `__fork_handlers`, and `__fork_generation_pointer` under `__ARCH_USE_MMU__`.

## Control Flow
- Runs atfork prepare handlers in reverse registration order, locks stdio list state, invokes `ARCH_FORK()`, then in the child resets stdio/fork locks and child handlers; in the parent unlocks stdio and runs parent handlers while dropping references.

## Dependencies
- Depends on `fork.h`, TLS thread ID fields, atomic operations, low-level futex wake, stdio internals, loader definitions, and architecture clone/fork macro.

## Integration Points
- Central coordination point for pthread_atfork, libc stdio lock safety, libpthread generation counters, and arch-specific clone syscall glue.

## Risks
- Deadlocks are possible if handler reference counts, stdio lock reset, or futex wakes are wrong; non-MMU builds exclude this implementation.

## Test/Build Signals
- Signals include multi-threaded fork/atfork tests, stdio-after-fork tests, child TID assertions, and target builds that verify every arch defines `ARCH_FORK`.
