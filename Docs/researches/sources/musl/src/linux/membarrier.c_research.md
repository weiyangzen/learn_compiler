# Research: sources/musl/src/linux/membarrier.c

## Purpose

Implements the Linux-specific libc entry point `__membarrier` by translating the public API to raw Linux syscall calls and musl return-value handling.

## Important APIs/Data Structures

Functions and aliases: `dummy_0`, `bcast_barrier`, `__membarrier`, `__membarrier_init`, `weak_alias(dummy_0 -> __tl_lock)`, `weak_alias(dummy_0 -> __tl_unlock)`, `weak_alias(__membarrier -> membarrier)`.

Data structures: `struct sigaction`.

Kernel/syscall identifiers: `SYS_membarrier`, `SYS_tkill`.

## Control Flow

`__membarrier` performs argument conversion and uses raw syscall dispatch for `SYS_membarrier`, `SYS_tkill`. It includes explicit fallback/translation branches. Raw negative errors are returned through `syscall`/`__syscall_ret` unless the source performs additional post-processing.

## Dependencies

Direct includes: `<sys/membarrier.h>`, `<semaphore.h>`, `<signal.h>`, `<string.h>`, `"pthread_impl.h"`, `"syscall.h"`.

Kernel boundary: `SYS_membarrier`, `SYS_tkill`.

## Integration Points

Integrated as a Linux extension or POSIX-adjacent libc symbol. It depends on `src/internal/syscall.h` for architecture-specific syscall dispatch and on public headers for ABI-visible types.

## Risks

ABI drift risk: syscall numbers, argument order, structure layout, and time64 compatibility must match the target architecture exactly.

## Test/Build Signals

Build signal: compile with the target architecture syscall headers so the referenced `SYS_*` and structure layouts are available. Runtime signal: syscall wrapper tests should cover success, kernel `ENOSYS`/`EINVAL` style failures, errno mapping, and any fallback branch present in the source.
