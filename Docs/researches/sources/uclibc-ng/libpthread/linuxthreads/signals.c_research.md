# Research: sources/uclibc-ng/libpthread/linuxthreads/signals.c

## Purpose
Implements pthread-aware signal masking, `pthread_kill`, `sigaction wrapping`, `sigwait`, `and thread-local raise`.

## Important APIs/Data Structures
Public APIs are `pthread_sigmask`, `pthread_kill`, `wrapped sigaction`, `sigwait`, `and raise. The static sighandler[NSIG] table stores user handlers`, `with architecture-specific old-style handler signatures via SIGCONTEXT`.

## Control Flow
`pthread_sigmask` prevents users from unblocking restart or blocking cancel/debug signals incorrectly. `pthread_kill` resolves a pthread id to its clone pid under the handle lock. Wrapped `sigaction` rejects internal signals and installs pthread trampoline handlers. The trampolines either satisfy `sigwait` by recording `p_signal` or mark `p_in_sighandler`, call the user handler, then restore state. `sigwait` installs dummy handlers as needed and waits with cancellation support.

## Dependencies
Depends on `pthread.h`, `internals.h`, `spinlock.h`, `bits/sigcontextinfo.h`, `libc sigaction`, `and gettid/tkill` syscalls.

## Integration Points
Works with `pthread.c internal restart/cancel/debug handlers`, `semaphore.c signal-handler detection`, `and ptlongjmp.c cleanup of p_in_sighandler`.

## Risks
Signal ABI details are architecture-sensitive. Incorrect internal-signal masking can break scheduler wakeups or cancellation. The handler table must preserve user handlers accurately for both `SA_SIGINFO` and legacy handlers.

## Test/Build Signals
Test blocked/unblocked masks, delivery to specific pthreads, user signal handlers, `sigwait`, `cancellation during sigwait`, `raise` targeting the current kernel thread, and architecture signal-context builds.
