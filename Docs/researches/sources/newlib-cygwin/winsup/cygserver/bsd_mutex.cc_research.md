# Research: sources/newlib-cygwin/winsup/cygserver/bsd_mutex.cc

## Purpose
`bsd_mutex.cc` provides the cygserver-side compatibility layer for BSD kernel-style mutexes and `msleep`/`wakeup` primitives used by the imported System V IPC implementations. It is compiled only under `__OUTSIDE_CYGWIN__` and maps BSD synchronization assumptions onto Win32 semaphores, events, thread priorities, and process handles.

## Important APIs/Data Structures
The file defines global `struct mtx Giant`, `mtx_init`, `_mtx_lock`, `mtx_owned`, `_mtx_assert`, `_mtx_unlock`, and `mtx_destroy`. The mutex implementation uses a Win32 semaphore rather than a Win32 mutex because BSD-style users can unlock outside the Windows owner rules. Sleep support centers on `msleep_sync_array`, whose records map an arbitrary wait identifier to a manual-reset event and a waiter count. `msleep_init`, `_msleep`, `wakeup`, and `wakeup_all` expose the BSD-style wait API.

## Control Flow
Mutex initialization creates a one-count semaphore and records debug ownership metadata. `_mtx_lock` waits indefinitely, records the owning Windows PID, and increments a diagnostic counter. `_mtx_unlock` clears ownership before releasing the semaphore and tolerates shutdown-time destroyed handles. `msleep_init` sizes the synchronization array from message queue and semaphore tunables. `_msleep` registers the identifier, optionally drops the caller mutex, adjusts thread priority, waits on the identifier event, global shutdown event, client process handle, and optionally the caller signal event, then restores priority and reacquires the mutex unless `PDROP` was set.

## Dependencies
This code depends on `woutsup.h`, `process.h`, `cygserver_ipc.h`, BSD constants from `<sys/smallprint.h>`, and System V tunables from `msginfo`, `seminfo`, `support_msgqueues`, and `support_semaphores`. It calls Win32 APIs such as `CreateSemaphore`, `WaitForSingleObject`, `WaitForMultipleObjects`, `CreateEvent`, and `SetThreadPriority`.

## Integration Points
`sysv_msg.cc`, `sysv_sem.cc`, and `sysv_shm.cc` use the mutex and sleep macros through `bsd_mutex.h`. Process exit and signal integration is carried through the `thread` object supplied to `_msleep`.

## Risks
The sleep array has a fixed maximum derived from IPC tunables, so incorrect sizing can panic. The owner field is diagnostic rather than an OS-enforced owner, so misuse can corrupt lock discipline. Shutdown behavior depends on invalid/closed handles being translated to removal-style errors.

## Test/Build Signals
Build coverage comes from compiling cygserver with `__OUTSIDE_CYGWIN__`. Runtime signals include System V IPC tests that block, wake, receive signals, and shut down while waiters exist.
