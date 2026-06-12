# Research: sources/valgrind/coregrind/m_libcsignal.c

## Purpose

`m_libcsignal.c` provides Valgrind core signal-set manipulation, signal mask/action wrappers, targeted signal delivery, and zero-timeout signal polling. It abstracts OS signal ABI differences while using direct syscalls.

## Important APIs and Data Structures

- Signal set APIs: `VG_(sigfillset)`, `VG_(sigemptyset)`, `VG_(isemptysigset)`, `VG_(isfullsigset)`, `VG_(iseqsigset)`, `VG_(sigaddset)`, `VG_(sigdelset)`, `VG_(sigismember)`, `VG_(sigaddset_from_set)`, `VG_(sigdelset_from_set)`, `VG_(sigintersectset)`, and `VG_(sigcomplementset)`.
- Syscall wrappers: `VG_(sigprocmask)`, `VG_(sigaction)`, `VG_(kill)`, `VG_(tkill)`, and `VG_(sigtimedwait_zero)`.
- `VG_(convert_sigaction_fromK_to_toK)` bridges old-action structures back into installable action structures, with special Darwin trampoline handling.
- Darwin-only `darwin_signal_demux` dispatches kernel signal trampoline calls to traditional or siginfo-style handlers and then performs `sigreturn`.

## Control Flow

Set operations manipulate `vki_sigset_t.sig[]` words directly and carefully ignore bits above `_VKI_MAXSIG` in emptiness/fullness/equality checks. `VG_(sigprocmask)` uses `rt_sigprocmask` where present, but Darwin uses `__pthread_sigmask` because plain `sigprocmask` is process-wide there.

`VG_(sigaction)` is simple syscall forwarding on Linux, Solaris, and FreeBSD. On Darwin, it copies the requested action, replaces `sa_tramp` with `darwin_signal_demux`, and uses guard words around the old-action buffer to assert the kernel writes only the expected structure. `VG_(sigtimedwait_zero)` is a direct timed wait on Linux/Solaris/FreeBSD; Darwin emulates polling by intersecting pending and blocked sets, temporarily installing a handler for one pending signal, using `sigsuspend_nocancel`, and restoring the previous handler.

## Dependencies

The module depends on core basics, debug logging, vki signal layouts, syscall numbers, libc base helpers, assertions, syscall execution, and process APIs. Darwin signal flow also relies on architecture-specific trap behavior and signal context constants.

## Integration Points

Core signal management uses this file to install Valgrind handlers, manage thread masks, deliver signals to lwps/threads, and poll pending signals during scheduling. `m_libcproc.c` uses `VG_(sigaction)` when implementing `VG_(system)`.

## Risks

Signal ABI mistakes are high impact. Darwin's `sigtimedwait_zero` is explicitly fragile and assumes Valgrind-enforced single-threadedness while it manipulates handlers and masks. Valid-signal bit masking must match platform `_VKI_NSIG` definitions. The Darwin trampoline must preserve calling conventions and use the correct `sigreturn` form for arm64 versus other architectures.

## Test and Build Signals

Signals include passing signal mask/action regression tests, correct delivery through `kill` and thread-directed kill APIs, no spurious high-bit differences in signal set comparisons, and Darwin tests that exercise both traditional and siginfo handlers without corrupting old-action structures.
