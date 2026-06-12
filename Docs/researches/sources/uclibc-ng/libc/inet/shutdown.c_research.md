# Research: sources/uclibc-ng/libc/inet/shutdown.c

## Purpose

`sources/uclibc-ng/libc/inet/shutdown.c` is a compile-selector translation unit for the uClibc-ng socket API `shutdown`. Its only executable purpose is to define `L_shutdown` and include `socketcalls.c`, causing the shared socket syscall implementation to emit just the `shutdown` wrapper.

## Important APIs/Data Structures

- Selector macro: `L_shutdown`.
- Public API emitted from `socketcalls.c`: `int shutdown(int sockfd, int how)`.
- Legacy multiplexed operation: `SYS_SHUTDOWN` when `__NR_socketcall` is used.
- Visibility/cancellation attributes are inherited from the selected block in `socketcalls.c`.

## Control Flow

The preprocessor defines `L_shutdown`, includes `socketcalls.c`, and discards every other `#ifdef L_*` block. The selected block marshals arguments for direct `shutdown` syscall or legacy `socketcall`, returning the kernel result through the uClibc syscall wrapper path.

## Dependencies

The file directly depends on `socketcalls.c. The included implementation depends on <sys/socket.h>`, `<sys/syscall.h>`, `cancellation wrappers`, `and architecture feature macros that decide direct syscall versus legacy socketcall` behavior.

## Integration Points

This source is integrated by the inet build as the object that exports `shutdown`. Code elsewhere in libc and user programs call `shutdown`, but the ABI-sensitive syscall logic stays centralized in `socketcalls.c`.

## Risks

The thin-file risk is selector drift: the macro name must match exactly one block in `socketcalls.c`. Behavioral risk comes from the included implementation, especially architecture-specific syscall availability and cancellation behavior for send-style calls.

## Test/Build Signals

Build validation is that compiling this file produces a single `shutdown` object without duplicate socket APIs. Runtime signals are syscall return values and errno propagation through direct syscall or `socketcall` fallback paths.
