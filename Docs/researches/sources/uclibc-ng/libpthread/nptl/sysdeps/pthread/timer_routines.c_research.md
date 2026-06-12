# Research: sources/uclibc-ng/libpthread/nptl/sysdeps/pthread/timer_routines.c

## Purpose
Implements the shared helper machinery behind the user-space POSIX timer emulation used by librt/NPTL. It owns the static timer pool, helper-thread pool, global timer mutex, timer queues, helper-thread lifecycle, expiry dispatch, and fork reinitialization behavior.

## Important APIs/data structures
The primary exported helpers are `__timer_init_once`, `__timer_thread_alloc`, `__timer_thread_dealloc`, `__timer_thread_queue_timer`, `__timer_thread_start`, `__timer_thread_wakeup`, `__timer_thread_find_matching`, `__timer_alloc`, `__timer_dealloc`, and `__timer_mutex_cancel_handler`. Static helpers include intrusive list operations, `thread_init`, `init_module`, `reinit_after_fork`, `thread_cleanup`, `thread_expire_timer`, `thread_func`, and `thread_attr_compare`. Important state includes `thread_array`, `__timer_array`, `__timer_mutex`, `__timer_init_once_control`, `__timer_init_failed`, `__timer_signal_thread_rclk`, `timer_free_list`, `thread_free_list`, and `thread_active_list`.

## Control flow
`__timer_init_once` initializes free lists and registers `reinit_after_fork` with `pthread_atfork`. Timer creation later allocates a `timer_node` and either reuses or starts a `thread_node`. Each helper thread runs `thread_func`, holds `__timer_mutex` while inspecting its ordered timer queue, sleeps with `pthread_cond_timedwait` until the head expiry, unlinks due timers, recomputes periodic expirations and overrun counts, and calls `thread_expire_timer` outside the mutex to deliver `SIGEV_NONE`, `SIGEV_SIGNAL`, or `SIGEV_THREAD` notifications. Cleanup restarts a helper when application cancellation unexpectedly kills a timer thread with queued work.

## Dependencies
Local includes/dependencies: `assert.h`, `errno.h`, `pthread.h`, `stddef.h`, `stdlib.h`, `string.h`, `sysdep.h`, `time.h`, `unistd.h`, `sys/syscall.h`, `posix-timer.h`, and `pthreadP.h`. It relies on pthread mutexes, condition variables, cleanup handlers, `pthread_create`, `pthread_atfork`, clock APIs, signal delivery via `rt_sigqueueinfo` or `pthread_kill`, and the structures declared in `posix-timer.h`.

## Integration points
This file is the common runtime backend for `timer_create.c`, `timer_delete.c`, `timer_settime.c`, `timer_gettime.c`, and `timer_getoverr.c`. It is pulled into librt by the NPTL makefiles, uses pthread helper threads for `SIGEV_THREAD`, and resets global queues after `fork` so a child process does not inherit inconsistent helper-thread state.

## Risks
The main risks are races between expiry, deletion, and helper-thread cleanup; stale timer ids from the fixed static pool; missed condition-variable wakeups when an inserted timer becomes the new queue head; incorrect overrun accounting for periodic timers; and inconsistent state after fork if reinitialization is skipped. Signal delivery fallback paths also differ depending on `__NR_rt_sigqueueinfo` availability.

## Test/build signals
Build signal is inclusion of this object in the librt/NPTL timer object list. Runtime coverage should exercise create/set/get/delete, one-shot and periodic timers, overruns, `SIGEV_NONE`, `SIGEV_SIGNAL`, `SIGEV_THREAD`, deletion while callbacks are active, helper-thread reuse by matching attributes, and fork followed by new timer use.
