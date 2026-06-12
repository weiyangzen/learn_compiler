# Research: sources/valgrind/helgrind/hg_intercepts.c

## Purpose

`hg_intercepts.c` is Helgrind's interception layer for thread and synchronization APIs that execute on the simulated CPU. It wraps pthread, Solaris thread, POSIX semaphore, GNAT tasking, and Qt mutex entry points so the Helgrind core can observe synchronization events through Valgrind client requests while still calling the original library functions.

The file translates real runtime events such as thread creation, joins, mutex lock/unlock, condition waits, barriers, spin locks, read-write locks, semaphores, and Qt `QMutex` operations into `_VG_USERREQ__HG_*` notifications. This lets the analysis engine maintain happens-before, lockset, lifecycle, and API-error state without directly replacing the platform threading implementation.

## Important APIs and Data Structures

- `PTH_FUNC()` and `LIBC_FUNC()` generate Valgrind wrapper symbols for libpthread, libc, or platform-specific sonames. The exact target depends on `VG_WRAP_THREAD_FUNCTION_*`, `VGO_freebsd`, and `VGO_darwin`.
- `DO_CREQ_v_W`, `DO_CREQ_v_WW`, `DO_CREQ_W_WW`, `DO_CREQ_v_WWW`, and `DO_CREQ_v_WWWW` are typed local client-request shims. They assert pointer/integer arguments fit in `Word` and call `VALGRIND_DO_CLIENT_REQUEST_*`.
- `DO_PthAPIerror()` reports failed threading API calls to Helgrind via `_VG_USERREQ__HG_PTH_API_ERROR`, using `lame_strerror()` for a compact errno description.
- `mythread_wrapper()` is the trampoline installed as the start routine for created threads. It records the child `pthread_t` using `_VG_USERREQ__HG_SET_MY_PTHREAD_T` before invoking the user's original start function.
- Worker functions with `_WRK` suffix implement common logic for multiple symbol variants, such as `pthread_create_WRK()`, `pthread_join_WRK()`, `mutex_lock_WRK()`, `pthread_cond_wait_WRK()`, `pthread_rwlock_wrlock_WRK()`, and `sem_wait_WRK()`.
- Solaris-specific runtime linker support stores original `_ti_bind_guard()` and `_ti_bind_clear()` pointers and replaces entries in the `_ld_libc()` interface so dynamic linker activity can be bracketed.
- `hg_in_exit` is a FreeBSD-specific global that suppresses Helgrind lock tracking for one mutex lock taken by newer FreeBSD `exit()` implementations.

## Control Flow

Each wrapper follows the same broad shape: get the original function with `VALGRIND_GET_ORIG_FN()`, emit one or more Helgrind client requests describing the synchronization transition, call the original through `CALL_FN_*`, emit post-call state, then report unexpected errors.

Thread creation is special. `pthread_create_WRK()` stores the user's start routine and argument in a temporary `xargs` array, disables Helgrind checking on that communication area, emits `PTHREAD_CREATE_BEGIN`, calls the original `pthread_create()` with `mythread_wrapper`, then emits `PTHREAD_CREATE_END`. The child wrapper records its own `pthread_t` and clears `xargs[2]`; the parent spins with `sched_yield()` until that happens, then re-enables checking. Solaris `thr_create_WRK()` mirrors this pattern for `thr_create()`.

Join wrappers call the original join operation first and notify Helgrind afterward with `PTHREAD_JOIN_POST` only on success. GNAT hooks model Ada task master/dependent relationships as join-like events by forwarding `system__tasking__debug__master_hook` and `master_completed_hook` calls to Helgrind-specific client requests.

Mutex and spin lock wrappers bracket acquisition and release. Normal locks use `LOCK_PRE` before the original call and `LOCK_POST` afterward with a success flag. Try/timed/clock lock variants set the try-lock flag and treat expected failure statuses such as `EBUSY` or `ETIMEDOUT` differently from API misuse. Unlock wrappers send `UNLOCK_PRE`, call the original, then send `UNLOCK_POST`.

Condition wait wrappers first ask Helgrind whether the mutex argument is valid. If so, they model the atomic release by sending mutex unlock pre-notification before the original wait call, then model reacquisition with mutex lock post-notification when the wait returns successfully or times out in the POSIX-defined reacquired state. They finish with `PTHREAD_COND_WAIT_POST`, including timeout and mutex-reacquired flags.

Read-write lock wrappers distinguish read versus write mode and try versus blocking acquisitions in `PTHREAD_RWLOCK_LOCK_PRE/POST`. Timed read/write wrappers use guard booleans to avoid duplicate client requests when platform implementations are layered over clock-based variants.

Semaphore wrappers model `sem_wait`, `sem_trywait`, `sem_timedwait`, and FreeBSD `sem_clockwait_np` as wait/acquire events, `sem_post` as post/release, and `sem_init`, `sem_open`, `sem_destroy`, and `sem_close` as lifecycle events. Qt `QMutex` wrappers map C++ methods and constructors/destructors onto the same mutex client requests as pthread mutexes.

## Dependencies

The file depends on Valgrind tool infrastructure headers for redirection, client requests, basic types, and platform configuration: `pub_tool_basics.h`, `pub_tool_redir.h`, `pub_tool_clreq.h`, `helgrind.h`, and `config.h`. It also uses C/POSIX headers including `pthread.h`, `errno.h`, `semaphore.h`, `fcntl.h`, `unistd.h`, `stdio.h`, `assert.h`, and `string.h`.

Platform-specific sections depend on `VGO_linux`, `VGO_darwin`, `VGO_freebsd`, `VGO_solaris`, `HAVE_PTHREAD_BARRIER_INIT`, `HAVE_PTHREAD_SPIN_LOCK`, `HAVE_PTHREAD_RWLOCK_T`, and related configuration macros. Solaris adds `<synch.h>`, `<thread.h>`, `pub_tool_libcassert.h`, and `pub_tool_vki.h`. FreeBSD uses `<osreldate.h>`.

The file ends by including `../shared/vg_replace_strmem.c`, so it also pulls in Valgrind's safe replacements for selected string/memory functions.

## Integration Points

The direct integration point is Helgrind's event handlers for `_VG_USERREQ__HG_*` requests, which are declared in `helgrind.h` and handled by the tool core. This file is the source of many high-level synchronization events consumed by Helgrind's lock, happens-before, condition-variable, semaphore, and thread lifecycle logic.

It also integrates with Valgrind's symbol wrapping mechanism through `I_WRAP_SONAME_FNNAME_ZZ()` and `I_WRAP_SONAME_FNNAME_ZU()`. Wrapper coverage must match libc/libpthread symbol versions and platform symbol naming conventions, including GNU versioned symbols, Darwin wildcard suffixes, FreeBSD libc placement, Solaris lower-level primitives, and Qt C++ mangled symbols.

The comment at the top identifies `tc20_verifywrap.c` as an important wrapper-coverage test: new wrappers should have a corresponding verification case so missing or non-engaging redirects are caught on different distributions.

## Risks

Wrapper ordering is correctness-critical. Emitting pre/post requests on the wrong side of the original call can create false happens-before edges, miss real synchronization, or report impossible lock states. The known "hole" between the library acquiring a lock and Helgrind observing it appears in several lock wrappers and is intentionally tolerated but still a sensitive race window.

Thread creation uses an unlocked parent-child stack handoff and a spin variable hidden from Helgrind checking. Changing that protocol can expose artificial races or let the parent reuse stack memory before the child records its `pthread_t`.

Condition waits are subtle because the wrapper must mirror atomic unlock-and-wait plus eventual mutex reacquisition, including timeout and invalid `timespec` behavior. Incorrect success flags can make Helgrind believe a mutex is held or released when the client runtime did the opposite.

Platform wrapper drift is a persistent risk. New libc symbol versions, weak aliases, lower-level Solaris primitives, or FreeBSD/Darwin placement changes can cause wrappers not to engage. Qt interception is intentionally incomplete and may over- or under-approximate dependencies for Qt synchronization constructs built above `QMutex`.

Error reporting must distinguish expected synchronization failures from API misuse. Treating `EBUSY`, `ETIMEDOUT`, Darwin `EDEADLK`, or platform-specific `ETIME` incorrectly would add noisy false API errors.

## Test/Build Signals

Build signals include successful compilation across Linux, Darwin, FreeBSD, and Solaris configurations, with and without pthread barriers, spin locks, and rwlocks. The wrapper macros must resolve to valid Valgrind redirect symbols for the selected libc/libpthread placement.

Runtime signals include `tc20_verifywrap.c` confirming wrappers engage, Helgrind tests for pthread creation/join, mutexes, condition variables, barriers, spin locks, rwlocks, semaphores, GNAT hooks, and Qt mutexes producing expected race reports or suppressions. Platform-specific tests should exercise versioned GNU symbols, Darwin suffix variants, Solaris `cond_*`/`rw_*`/`sema_*` lower-level wrappers, and FreeBSD libc semaphore wrappers.

Diagnostic signals include absence of unexpected `_VG_USERREQ__HG_PTH_API_ERROR` reports for valid programs, correct "first observed" and destroy handling for synchronization objects, and stable behavior for short-lived threads where creation and join ordering is easy to mis-model.
