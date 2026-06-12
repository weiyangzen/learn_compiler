# Research: sources/uclibc-ng/libpthread/nptl/sysdeps/pthread/posix-timer.h

## Purpose
Declares the shared data structures and helper entry points for the NPTL user-space POSIX timer implementation. It is the contract between the public `timer_*` source files and `timer_routines.c`.

## Important APIs/data structures
Important structures are `struct list_links`, `struct thread_node`, and `struct timer_node`. `thread_node` tracks helper-thread list links, a timer queue, `pthread_t id`, `pthread_attr_t attr`, condition variable, current timer, captured creator thread, existence flag, and clock id. `timer_node` stores list links, `sigevent`, current `itimerspec`, expiry time, clock id, creator pid, overrun count, refcount, in-use state, and owner helper thread. The header declares `__timer_array`, `__timer_mutex`, `__timer_init_once_control`, `__timer_init_failed`, `__timer_signal_thread_rclk`, id conversion macros, list unlink helper `list_unlink_ip`, and helper functions including allocation, deallocation, queueing, startup, wakeup, and mutex cancellation.

## Control flow
The header itself is declarative, but it defines the object graph used by timer control flow: public timer calls lock `__timer_mutex`, convert a `timer_t` to a `timer_node`, queue or remove the node from a helper thread, and use the helper functions from `timer_routines.c` to start/wake workers and manage free lists.

## Dependencies
Local includes/dependencies: `limits.h` and `signal.h`, plus pthread/time types visible through including source files. It depends on `pthread_mutex_t`, `pthread_once_t`, `pthread_cond_t`, `pthread_attr_t`, `clockid_t`, `timer_t`, `struct sigevent`, `struct itimerspec`, and `struct timespec` being available to implementation files.

## Integration points
Included by `timer_create.c`, `timer_delete.c`, `timer_getoverr.c`, `timer_gettime.c`, `timer_settime.c`, and `timer_routines.c`. Its object layouts are private to the timer implementation but must remain consistent across all those translation units.

## Risks
Because `timer_id2ptr` treats `timer_t` as a direct pointer to `timer_node`, stale ids and lifetime management are critical. The fixed static timer pool limits capacity, and all callers must honor the global mutex/refcount protocol to avoid use-after-free during callback delivery or deletion.

## Test/build signals
Build signal is successful compilation of all listed timer sources against this header. Runtime tests should cover timer id creation/deletion, queue ordering, periodic intervals, overrun counts, refcount behavior, helper-thread matching by attributes, and invalid/stale timer ids.
