# Research: sources/uclibc-ng/libc/inet/socket.c

## Purpose

`sources/uclibc-ng/libc/inet/socket.c` is a compile-selector translation unit for the uClibc-ng socket API `socket`. Its only executable purpose is to define `L_socket` and include `socketcalls.c`, causing the shared socket syscall implementation to emit just the `socket` wrapper.

## Important APIs/Data Structures

- Selector macro: `L_socket`.
- Public API emitted from `socketcalls.c`: `int socket(int family, int type, int protocol)`.
- Legacy multiplexed operation: `SYS_SOCKET` when `__NR_socketcall` is used.
- Visibility/cancellation attributes are inherited from the selected block in `socketcalls.c`.

## Control Flow

The preprocessor defines `L_socket`, includes `socketcalls.c`, and discards every other `#ifdef L_*` block. The selected block marshals arguments for direct `socket` syscall or legacy `socketcall`, returning the kernel result through the uClibc syscall wrapper path.

## Dependencies

The file directly depends on `socketcalls.c. The included implementation depends on <sys/socket.h>`, `<sys/syscall.h>`, `cancellation wrappers`, `and architecture feature macros that decide direct syscall versus legacy socketcall` behavior.

## Integration Points

This source is integrated by the inet build as the object that exports `socket`. Code elsewhere in libc and user programs call `socket`, but the ABI-sensitive syscall logic stays centralized in `socketcalls.c`.

## Risks

The thin-file risk is selector drift: the macro name must match exactly one block in `socketcalls.c`. Behavioral risk comes from the included implementation, especially architecture-specific syscall availability and cancellation behavior for send-style calls.

## Test/Build Signals

Build validation is that compiling this file produces a single `socket` object without duplicate socket APIs. Runtime signals are syscall return values and errno propagation through direct syscall or `socketcall` fallback paths.
