# Research: sources/newlib-cygwin/winsup/cygwin/thread.cc

## Purpose
This file is Cygwin's Windows-backed implementation of POSIX thread and synchronization APIs. It builds pthread objects, attributes, mutexes, condition variables, rwlocks, barriers, spinlocks, pthread keys, cancellation, `pthread_once`, atfork callbacks, thread names, scheduling wrappers, affinity wrappers, and POSIX semaphores on top of Win32/NT handles and Cygwin TLS/process infrastructure.

## Important APIs/data structures
- Exported C APIs include `pthread_create`, `pthread_exit`, `pthread_join`, `pthread_detach`, `pthread_cancel`, `pthread_self`, `pthread_equal`, `pthread_once`, `pthread_atfork`, `pthread_kill`, `pthread_sigmask`, `pthread_get/setschedparam`, affinity functions, all pthread attribute accessors, pthread key APIs, mutex/cond/rwlock/barrier/spinlock APIs, and `pthread_getcpuclockid`.
- Internal classes include `pthread`, `pthread_attr`, `pthread_cond`, `pthread_rwlock`, `pthread_mutex`, `pthread_spinlock`, `pthread_key`, `semaphore`, `pthread_barrier`, `pthread_null`, and `MTinterface`.
- Global/static registries such as `pthread::threads`, `pthread_cond::conds`, `pthread_rwlock::rwlocks`, `pthread_mutex::mutexes`, `semaphore::semaphores`, and `pthread_key::keys` support lifecycle tracking and fork fixups.
- Magic-checked `verifyable_object` states guard public pointer handles against invalid, initializer, and destroyed objects.

## Control flow
- Process startup calls `MTinterface::Init()` to initialize static initializer locks for mutexes, condvars, and rwlocks. `pthread::init_mainthread()` constructs or reuses the main `pthread`, duplicates the current Windows thread handle, creates a cancel event, marks the mutex recursive, and registers TLS.
- `pthread_create` allocates a `pthread`, copies attributes, creates a cancel event, then calls `create_posix_thread` with `pthread::thread_init_wrapper`. The wrapper installs inherited signal mask and TLS, names the thread, runs the user function, then funnels completion through `pthread::exit`.
- Thread exit runs cleanup handlers and pthread-key destructors, marks return state for joiners or deletes detached objects, releases Cygwin TLS, and exits the Windows thread unless it is the final thread, in which case the process exits.
- Cancellation sets a cancel flag/event for deferred mode. Asynchronous mode suspends the target, rewrites the instruction pointer to `static_cancel_self` only if the target is not inside Windows kernel code, then resumes and still sets the cancel event for blocking waits.
- Mutexes are event-backed with an interlocked `lock_counter`, owner tracking, and recursion counters. Condvars use internal mutexes plus a semaphore to release one or all waiters while preserving the associated mutex identity. Rwlocks use a mutex, reader list, and reader/writer condvars. Barriers combine a mutex, condvar, cycle counter, and waiting count.
- `pthread_once` uses bit flags in `once_control->state`, interlocked operations, and a mutex. Atfork runs prepare callbacks, locks stdio, performs per-class fork snapshots/fixups, then runs parent or child callbacks.
- Semaphore APIs allocate Windows semaphores; named semaphores reuse existing process-local entries by hash/LUID/fd, and wait paths use `cygwait` to integrate cancellation and signals.

## Dependencies
- Depends on Cygwin internals for TLS (`_my_tls`, `_cygtls`), process state (`myself`, `MT_INTERFACE`), cygheap TLS lookup, signal delivery (`sig_send`, `handle_sigprocmask`), scheduling (`sched_*` helpers), waits (`cygwait`), time conversion (`clock_gettime`, `valid_timespec`, `get_clock`), and Win32/NT handles.
- Uses Windows primitives including `CreateEvent`, `CreateSemaphore`, `DuplicateHandle`, `SuspendThread`, `ResumeThread`, `GetThreadContext`, `SetThreadContext`, `WaitForSingleObject`, `TlsAlloc`, and `TlsFree`.
- Relies on `thread.h` class definitions and initializer constants, `cygtls.h`, `ntdll.h`, and scheduler definitions outside this file.

## Integration points
- Public POSIX pthread and semaphore symbols exported from this file are the main libc-facing integration surface.
- Fork/exec handling integrates through `MTinterface::fixup_before_fork` and `fixup_after_fork`, resetting thread counts, private synchronization handles, pthread keys, and semaphores after `fork`.
- Signal delivery uses each pthread's `cygtls` pointer and cancel event; blocking APIs are expected to include `pthread_testcancel` or wait on cancel-aware `cygwait` flags.
- Thread CPU clocks are encoded by `THREADID_TO_CLOCKID`, while timed wait APIs share `pthread_convert_abstime` with clock IDs from the Cygwin clock subsystem.

## Risks
- Asynchronous cancellation is inherently fragile: it edits suspended thread context and intentionally avoids threads detected inside kernel code, so missed cancellation points and Windows wait edge cases remain likely regression areas.
- Many public APIs accept user pointers and only some are wrapped in `__try`; invalid pointers can still stress object validation and error mapping.
- Process-shared pthread mutex/cond/rwlock support is mostly rejected or unimplemented, while semaphores have separate shared/named behavior.
- Static initializer conversion relies on process-local locks and pointer sentinels; races here can corrupt pthread object handles.
- Fork fixups must close or recreate Windows handles exactly once. Regressions can leak handles, resurrect invalid waiters, or leave stale TLS/key state in the child.
- Timeouts are converted to NT absolute or relative 100 ns units; clock selection, leap-second adjustment for `CLOCK_TAI`, and immediate-timeout semantics are sensitive.

## Test/build signals
- Build coverage should compile this C++ file with `thread.h` class definitions, NT context macros for supported architectures, and Cygwin's SEH-style `__try` support.
- Runtime tests should cover pthread lifecycle, join/detach races, cancellation while blocked in condvar/rwlock/semaphore waits, cleanup-handler recursion, TLS destructor iteration, `pthread_once` concurrency, atfork ordering, timed waits across `CLOCK_REALTIME` and monotonic-like clocks, and post-fork private synchronization reset.
- Architecture-specific tests are needed for async cancellation stack/instruction pointer adjustment on x86_64 and aarch64.
