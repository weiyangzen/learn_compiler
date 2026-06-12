# Research: sources/newlib-cygwin/winsup/cygwin/wait.cc

## Purpose
Provides POSIX wait-family entry points on top of Cygwin child, signal, cancellation, and wait-queue machinery.

## Important APIs/data structures
Exports `wait`, `waitpid`, `wait3`, and `wait4`; uses TLS wait queue `_my_tls.wq`, `cygwait`, `sig_dispatch_pending`, `_my_tls.call_signal_handler`, errno helpers, and `struct rusage`.

## Control flow
Wrapper functions normalize to `wait4`; `wait4` validates options, clears optional rusage, fills the TLS wait request, waits with cancellation support, maps no-child/interrupted/invalid outcomes to errno, copies status on success, logs, resets wait status, and returns pid or error.

## Dependencies
Depends on `sigproc.h`, `thread.h`, `cygtls.h`, `cygwait.h`, `<sys/wait.h>`, and child process bookkeeping elsewhere in Cygwin.

## Integration points
Integrated with libc syscall stubs, SIGCHLD delivery, child lifecycle tracking, and pthread cancellation.

## Risks
The file notes wait use is not thread-safe across multiple threads; queue or signal mistakes can produce missed child status, wrong `ECHILD`/`EINTR`, or cancellation bugs.

## Test/build signals
Testsuite entries include `winsup.api/waitpid` and LTP `wait02`, `wait401`, and `wait402`.
