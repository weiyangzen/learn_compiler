# Research: sources/newlib-cygwin/winsup/cygwin/local_includes/thread.h

Purpose: Declares Cygwin's pthread, mutex, condition, key, rwlock, barrier, semaphore, and thread bookkeeping classes. It maps POSIX threading APIs onto Windows events, TLS, handles, and Cygwin-specific fork/cancel behavior.

Important APIs/data structures: `fast_mutex` is a lightweight event-backed lock. `verifyable_object` and magic constants validate pthread object types. Template `List` plus `List_insert`/`List_remove` manage lock-protected intrusive lists. Classes include `pthread_key`, `pthread_attr`, `pthread_mutexattr`, `pthread_mutex`, `pthread_spinlock`, `pthread`, `pthread_null`, `pthread_condattr`, `pthread_cond`, `pthread_barrierattr`, `pthread_barrier`, `pthread_rwlockattr`, `pthread_rwlock`, `pthread_once`, `semaphore`, `callback`, and `MTinterface`.

Control flow: Static pthread API methods validate opaque objects, lazily initialize objects when needed, create Windows threads, attach TLS, manage cancellation events, run cleanup handlers, join/detach, and perform fork fixups. Mutex/condition/rwlock/barrier/semaphore methods translate POSIX operations into Windows waits/events and maintain ownership/counting state.

Dependencies: Includes `<pthread.h>`, `<limits.h>`, `security.h`, `<errno.h>`, `cygerrno.h`, and `cygwait.h`; uses Windows `HANDLE`, atomics, TLS APIs, scheduler/resource helpers, `_cygtls`, and `user_data->threadinterface`.

Integration points: Public pthread/libc threading APIs, Cygwin TLS, signal cancellation, fork atfork handlers, resource limits, and runtime initialization use these declarations.

Risks: Object magic validation must distinguish invalid, live, and static initializer objects. Fork fixups for lists, keys, mutexes, and threads are critical. Cancellation and cleanup handlers are asynchronous-sensitive. Recursion counters and owner tracking must preserve POSIX mutex semantics.

Test/build signals: Build should validate all pthread opaque mappings. Runtime signals include thread create/join/detach, key destructors with POSIX iterations, mutex types, cond timed waits, rwlock reader/writer behavior, barriers, semaphores, cancellation points, atfork prepare/parent/child, and static initializer use.
