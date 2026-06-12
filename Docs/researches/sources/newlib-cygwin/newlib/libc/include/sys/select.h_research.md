# Research: sources/newlib-cygwin/newlib/libc/include/sys/select.h

## Purpose
This header exposes the POSIX `select`/`pselect` descriptor set interface. It defines `fd_set`, bit manipulation macros, and function prototypes while coordinating `sigset_t`, `timeval`, and `timespec` dependencies.

## Important APIs/Data Structures
Important definitions include `sigset_t`, `__fd_mask`, `fd_mask`, `_NFDBITS`, `NFDBITS`, `fd_set` with `__fds_bits`, and macros `FD_CLR`, `FD_COPY`, `FD_ISSET`, `FD_SET`, and `FD_ZERO`. It declares `select` and `pselect`.

## Control Flow
Macro control computes the mask word and array index from the descriptor number. `FD_ZERO` loops over the fixed-size bit array. Compile-time control only supplies typedefs if they have not already been declared.

## Dependencies
It includes `sys/cdefs.h`, `sys/_sigset.h`, `sys/_timeval.h`, and `sys/timespec.h`. It relies on `FD_SETSIZE` coming from the wider header environment if not defined locally by dependencies.

## Integration Points
Networking, terminal, pipe, and embedded event loops integrate through this header. `sys/time.h` includes `sys/select.h` under BSD/POSIX visibility, so include cycles are managed by guards.

## Risks
The descriptor macros do not bounds-check `n`; callers can write past `fd_set` storage if `n >= FD_SETSIZE` or negative. ABI depends on `__fd_mask` size and `FD_SETSIZE` consistency between application and libc.

## Test/Build Signals
Tests should compile include orders with `sys/time.h`, `sys/types.h`, and `sys/select.h`. Unit tests should verify set/clear/copy/zero behavior at word boundaries and runtime `select`/`pselect` behavior for timeout and signal-mask cases.
