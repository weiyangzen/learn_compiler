# Research: sources/musl/src/linux/clone.c

## Purpose

Implements the Linux-specific libc entry point `clone` by translating the public API to raw Linux syscall calls and musl return-value handling.

## Important APIs/Data Structures

Functions and aliases: `clone_start`, `clone`.

Data structures: `struct clone_start_args`.

Macros/constants: `_GNU_SOURCE`.

## Control Flow

`clone` performs argument conversion and uses raw syscall dispatch for the target kernel operation It includes explicit fallback/translation branches. Raw negative errors are returned through `syscall`/`__syscall_ret` unless the source performs additional post-processing.

## Dependencies

Direct includes: `<stdarg.h>`, `<unistd.h>`, `<sched.h>`, `"pthread_impl.h"`, `"syscall.h"`, `"lock.h"`, `"fork_impl.h"`.

## Integration Points

Integrated as a Linux extension or POSIX-adjacent libc symbol. It depends on `src/internal/syscall.h` for architecture-specific syscall dispatch and on public headers for ABI-visible types.

## Risks

ABI drift risk: syscall numbers, argument order, structure layout, and time64 compatibility must match the target architecture exactly.

## Test/Build Signals

Build signal: compile with the target architecture syscall headers so the referenced `SYS_*` and structure layouts are available. Runtime signal: syscall wrapper tests should cover success, kernel `ENOSYS`/`EINVAL` style failures, errno mapping, and any fallback branch present in the source.
