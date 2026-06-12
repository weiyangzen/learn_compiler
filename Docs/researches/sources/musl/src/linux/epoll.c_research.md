# Research: sources/musl/src/linux/epoll.c

## Purpose

Implements the Linux-specific libc entry point `epoll_create` by translating the public API to raw Linux syscall calls and musl return-value handling.

## Important APIs/Data Structures

Functions and aliases: `epoll_create`, `epoll_create1`, `epoll_ctl`, `epoll_pwait`, `epoll_wait`.

Data structures: `struct epoll_event`.

Kernel/syscall identifiers: `SYS_epoll_create1`, `SYS_epoll_create`, `SYS_epoll_ctl`, `SYS_epoll_pwait`, `SYS_epoll_wait`.

## Control Flow

`epoll_create` performs argument conversion and uses cancellation-point syscall variants for `SYS_epoll_create1`, `SYS_epoll_create`, `SYS_epoll_ctl`, `SYS_epoll_pwait`, `SYS_epoll_wait`. It includes explicit fallback/translation branches. Raw negative errors are returned through `syscall`/`__syscall_ret` unless the source performs additional post-processing.

## Dependencies

Direct includes: `<sys/epoll.h>`, `<signal.h>`, `<errno.h>`, `"syscall.h"`.

Kernel boundary: `SYS_epoll_create1`, `SYS_epoll_create`, `SYS_epoll_ctl`, `SYS_epoll_pwait`, `SYS_epoll_wait`.

## Integration Points

Integrated as a Linux extension or POSIX-adjacent libc symbol. It depends on `src/internal/syscall.h` for architecture-specific syscall dispatch and on public headers for ABI-visible types.

## Risks

ABI drift risk: syscall numbers, argument order, structure layout, and time64 compatibility must match the target architecture exactly. Cancellation behavior must remain consistent with POSIX cancellation-point expectations.

## Test/Build Signals

Build signal: compile with the target architecture syscall headers so the referenced `SYS_*` and structure layouts are available. Runtime signal: syscall wrapper tests should cover success, kernel `ENOSYS`/`EINVAL` style failures, errno mapping, and any fallback branch present in the source.
