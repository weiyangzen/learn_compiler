# Research: sources/newlib-cygwin/newlib/libc/include/sys/signal.h

## Purpose
This header defines Newlib's signal types, constants, action structures, and signal-related prototypes. It supports POSIX, BSD/XSI, Cygwin override, RTEMS-specific action layout, realtime signals, alternate stacks, pthread signal functions, and issue-8-style signal name conversion.

## Important APIs/Data Structures
Key types include `sigset_t`, `union sigval`, `struct sigevent`, `siginfo_t`, `_sig_func_ptr`, `struct sigaction`, and `stack_t`. It defines signal event constants, `SI_*` causes, `SA_*` flags, stack constants, `SIG_SETMASK`/`SIG_BLOCK`/`SIG_UNBLOCK`, and prototypes for `kill`, `sigaction`, set manipulation, waits, `sigqueue`, `pthread_kill`, `sigaltstack`, `sig2str`, and `str2sig`.

## Control Flow
Compile-time control delegates all Cygwin content to `cygwin/signal.h`, emits realtime structures only for realtime/POSIX visibility, and chooses RTEMS versus generic `struct sigaction` layout. For non-Cygwin/non-RTEMS targets, several signal-set operations are macros that bit-twiddle a scalar `sigset_t`.

## Dependencies
It includes `_ansi.h`, `sys/cdefs.h`, `sys/features.h`, `sys/types.h`, `sys/_sigset.h`, `sys/_timespec.h`, and `stdint.h`. Pthread-visible prototypes depend on `pthread_t` and `pthread_attr_t` from `sys/types.h`.

## Integration Points
Process control, pthreads, timers, asynchronous I/O, and signal handling implementations use this header. `sys/wait.h`, time/timer APIs, and POSIX tests rely on the same signal number and mask contracts.

## Risks
The scalar signal-set macros assume signal numbers fit in the underlying bit width and shift by `sig`, which can be undefined for large values. Structure layout differs for Cygwin and RTEMS. Feature-test macros can change whether prototypes or aliases such as `sigpause` are visible.

## Test/Build Signals
Compile matrices should cover Cygwin, RTEMS, generic POSIX, BSD, XSI, GNU/default, and strict modes. Runtime tests should cover signal mask operations, `sigaction`, alternate stack setup, realtime queued values when supported, and `sig2str`/`str2sig` visibility.
