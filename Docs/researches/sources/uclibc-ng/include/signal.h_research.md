# Research: sources/uclibc-ng/include/signal.h

## Purpose

`signal.h` declares ISO C, POSIX, BSD, GNU, real-time, and thread-aware signal types, constants, and APIs as enabled by uClibc-ng feature configuration.

## Important APIs and Data Structures

Important types include `sig_atomic_t`, `sigset_t`, `__sighandler_t`, `optional sighandler_t/sig_t`, `pid_t`, `uid_t`, `siginfo_t`, `struct sigaction`, `struct sigvec`, `and struct sigaltstack. APIs cover handler installation`, `kill/killpg/raise`, `signal-set operations`, `sigprocmask`, `sigsuspend`, `sigaction`, `pending/waiting`, `real-time wait/queue`, `alt stacks`, `obsolete X/Open helpers`, `and internal __libc_current_sigrtmin/max`.

## Control Flow

Header control flow is extensive: `__need_*` modes expose only selected typedefs; full inclusion imports arch bits headers and gates APIs by POSIX/BSD/GNU/realtime/thread macros. Runtime flow is in libc and kernel signal delivery.

## Dependencies

Dependencies include `<features.h>`, `<bits/sigset.h>`, `<bits/types.h>`, `<bits/signum.h>`, and conditional bits headers for siginfo, sigaction, sigcontext, sigstack, pthread signal support, time, and ucontext.

## Integration Points

It integrates with almost every process-control path, libc signal wrappers, pthread signal handling, process management tools, and code that depends on real-time signal ranges.

## Risks

Risks include feature-macro-sensitive declarations, obsolete SysV/BSD semantic switches for `signal`, arch-specific sigset sizing, cancellation behavior for wait/suspend calls, and async-signal-safety mistakes in users.

## Test and Build Signals

Signals include compiling C/POSIX/BSD/GNU signal consumers, tests for signal-set operations, handler install/raise behavior, and real-time signal APIs when enabled.
