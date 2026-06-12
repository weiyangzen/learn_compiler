# Research: sources/uclibc-ng/libc/inet/send.c

## Purpose

`sources/uclibc-ng/libc/inet/send.c` is a compile-selector translation unit for the uClibc-ng socket API `send`. Its only executable purpose is to define `L_send` and include `socketcalls.c`, causing the shared socket syscall implementation to emit just the `send` wrapper.

## Important APIs/Data Structures

- Selector macro: `L_send`.
- Public API emitted from `socketcalls.c`: `ssize_t send(int sockfd, const void *buffer, size_t len, int flags)`.
- Legacy multiplexed operation: `SYS_SEND` when `__NR_socketcall` is used.
- Visibility/cancellation attributes are inherited from the selected block in `socketcalls.c`.

## Control Flow

The preprocessor defines `L_send`, includes `socketcalls.c`, and discards every other `#ifdef L_*` block. The selected block marshals arguments for direct `send` syscall, fallback to `sendto(..., NULL, 0)`, or legacy `socketcall`, returning the kernel result through the uClibc syscall wrapper path.

## Dependencies

The file directly depends on `socketcalls.c. The included implementation depends on <sys/socket.h>`, `<sys/syscall.h>`, `cancellation wrappers`, `and architecture feature macros that decide direct syscall versus legacy socketcall` behavior.

## Integration Points

This source is integrated by the inet build as the object that exports `send`. Code elsewhere in libc and user programs call `send`, but the ABI-sensitive syscall logic stays centralized in `socketcalls.c`.

## Risks

The thin-file risk is selector drift: the macro name must match exactly one block in `socketcalls.c`. Behavioral risk comes from the included implementation, especially architecture-specific syscall availability and cancellation behavior for send-style calls.

## Test/Build Signals

Build validation is that compiling this file produces a single `send` object without duplicate socket APIs. Runtime signals are syscall return values and errno propagation through direct syscall or `socketcall` fallback paths.
