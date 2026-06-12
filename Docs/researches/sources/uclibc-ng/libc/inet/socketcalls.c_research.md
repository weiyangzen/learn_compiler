# Research: sources/uclibc-ng/libc/inet/socketcalls.c

## Purpose

`socketcalls.c` centralizes uClibc-ng socket syscall wrappers. It is included by small selector translation units that define one `L_*` macro, and it emits the selected socket function with direct syscall, legacy `socketcall`, cancellation, visibility, and architecture feature handling.

## Important APIs/Data Structures

- Selector blocks: `L_accept`, `L_accept4`, `L_bind`, `L_connect`, `L_getpeername`, `L_getsockname`, `L_getsockopt`, `L_listen`, `L_recv`, `L_recvfrom`, `L_recvmsg`, `L_recvmmsg`, `L_send`, `L_sendmsg`, `L_sendmmsg`, `L_sendto`, `L_setsockopt`, `L_shutdown`, `L_socket`, `and L_socketpair`.
- Legacy operation constants: `SYS_SOCKET` through `SYS_SENDMMSG` for `__NR_socketcall`.
- Cancellation wrappers: `CANCELLABLE_SYSCALL` and `__NC(...)` for blocking operations.
- Time64 support: `recvmmsg_time64` path via `internal/time64_helpers.h` when configured.

## Control Flow

For each selected API, the file first prefers the architecture-specific direct syscall number. If the direct syscall is absent and `__NR_socketcall` exists, it marshals arguments into an `unsigned long args[]` array and calls `__socketcall` with the matching operation ID. Some wrappers fall back to related syscalls, such as `send` through `sendto` and `recv` through `recvfrom`. Blocking calls are wrapped through cancellation macros; simple state-changing calls return direct syscall results.

## Dependencies

It depends on `<sys/syscall.h>`, `<sys/socket.h>`, `<cancel.h>`, `<bits/kernel-features.h>`, optional time64 helpers, and architecture macros that expose or suppress syscall numbers. It deliberately undefines direct socket syscall numbers on selected architectures to force the legacy path.

## Integration Points

Every small socket source file in this group includes this implementation with a single selector. The resulting objects provide libc's socket ABI and are used by resolver/networking code and applications.

## Risks

Risks include wrong syscall availability assumptions, argument array type/width mistakes on legacy `socketcall`, missing cancellation points for blocking operations, and duplicate symbol emission if multiple selectors are defined at once. Architecture-specific undefines must stay aligned with kernel ABI reality.

## Test/Build Signals

Build signals are one object per selector source and absence of duplicate socket symbols. Runtime tests should cover success and errno paths for direct syscall and legacy `socketcall` architectures, cancellation behavior for blocking send/receive/connect/accept calls, and time64 `recvmmsg` where enabled.
