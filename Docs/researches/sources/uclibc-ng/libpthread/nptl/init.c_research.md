# Research: sources/uclibc-ng/libpthread/nptl/init.c

## Purpose
Performs minimal NPTL startup for the initial thread in uClibc-ng. It initializes the main thread descriptor, TLS sizing, robust futex support, cancellation and setxid signal handlers, default stack size, debugger hooks, libc/fork integration, SMP detection, and thread-aware stdio state.

## Important APIs/Data Structures
Exports `__pthread_initialize_minimal_internal`, strong-aliases it as `__pthread_initialize_minimal`, defines `__pthread_get_minstack`, and owns globals `__static_tls_size`, `__static_tls_align_m1`, `__set_robust_list_avail`, `__have_futex_clock_realtime`, and `__xidcmd`. Internal handlers `sigcancel_handler` and `sighandler_setxid` manipulate `struct pthread.cancelhandling` and `struct xid_command`.

## Control Flow
Initialization is guarded by a static flag. It sets the main TCB TID through `set_tid_address`, installs specific-data block zero, marks the initial stack as user-provided, initializes robust-list metadata, probes private futex and realtime futex support, records stack bounds, inserts the initial thread into `__stack_user`, installs `SIGCANCEL` and `SIGSETXID` handlers, unblocks those signals, computes static TLS size and default stack size from rlimits and page size, hooks dynamic linker TLS callbacks, registers fork generation with libc, detects SMP, and flips stdio streams into thread-aware locking mode.

## Dependencies
Depends on syscall wrappers, `pthreadP.h`, TLS and dynamic loader headers, `fork.h`, `lowlevellock.h`, kernel feature macros, signal APIs, stack defaults, and uClibc stdio globals. It also relies on cancellation bit definitions and robust-list offsets shared with mutex code.

## Integration Points
This is the root initializer for the NPTL subset. Thread creation, cancellation, robust mutexes, libc cancellation points, setuid/setgid propagation, debugger support, and default stack allocation all depend on the state established here.

## Risks
Early-init ordering is fragile: TLS, futex capability probes, signal masks, robust-list offsets, and stdio locking all affect later concurrency semantics. Incorrect signal validation would be security-sensitive, and wrong stack/TLS sizing can break thread creation or unwinding.

## Test/Build Signals
Build signals include availability of kernel syscall numbers and architecture TLS macros. Runtime signals include successful startup of threaded programs, async cancellation delivery, setxid propagation across threads, robust mutex owner-death behavior, and stack-size tests using rlimit edge cases.
