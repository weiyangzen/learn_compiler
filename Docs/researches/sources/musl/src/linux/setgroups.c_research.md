# Research: sources/musl/src/linux/setgroups.c

## Purpose

Implements the Linux-specific libc entry point `setgroups` by translating the public API to raw Linux syscall calls and musl return-value handling.

## Important APIs/Data Structures

Functions and aliases: `do_setgroups`, `setgroups`.

Data structures: `struct ctx`.

Macros/constants: `_GNU_SOURCE`.

Kernel/syscall identifiers: `SYS_setgroups`, `SYS_kill`, `SYS_getpid`.

## Control Flow

`setgroups` performs argument conversion and uses raw syscall dispatch for `SYS_setgroups`, `SYS_kill`, `SYS_getpid`. It includes explicit fallback/translation branches. Raw negative errors are returned through `syscall`/`__syscall_ret` unless the source performs additional post-processing.

## Dependencies

Direct includes: `<unistd.h>`, `<signal.h>`, `"syscall.h"`, `"libc.h"`.

Kernel boundary: `SYS_setgroups`, `SYS_kill`, `SYS_getpid`.

## Integration Points

Integrated as a Linux extension or POSIX-adjacent libc symbol. It depends on `src/internal/syscall.h` for architecture-specific syscall dispatch and on public headers for ABI-visible types.

## Risks

ABI drift risk: syscall numbers, argument order, structure layout, and time64 compatibility must match the target architecture exactly.

## Test/Build Signals

Build signal: compile with the target architecture syscall headers so the referenced `SYS_*` and structure layouts are available. Runtime signal: syscall wrapper tests should cover success, kernel `ENOSYS`/`EINVAL` style failures, errno mapping, and any fallback branch present in the source.
