# Research: sources/rust/src/tools/miri/src/shims/unix/sync.rs

## Purpose

This file implements shared Unix pthread synchronization shims for Miri: mutex attributes, mutexes, rwlocks, condition-variable attributes, condition variables, and timed waits. It models initialization, static initializers, blocking, wakeups, destruction, and platform layout differences on top of Miri's concurrency primitives.

## Important APIs and Data Structures

- `bytewise_equal` compares target memory against libc static initializer values.
- `PTHREAD_UNINIT` and `PTHREAD_INIT` are in-memory marker bytes used with immovable sync-object tracking.
- `MutexKind` distinguishes normal, default, recursive, and error-check mutex behavior.
- `PthreadMutex`, `PthreadRwLock`, and `PthreadCondvar` wrap Miri `MutexRef`, `RwLockRef`, and `CondvarRef` plus condvar clock metadata.
- Helper families compute target-specific marker offsets, read/write attr fields, translate mutex kinds, lazily detect static initializers, and create sync objects.
- Public methods implement `pthread_mutexattr_*`, `pthread_mutex_*`, `pthread_rwlock_*`, `pthread_condattr_*`, and `pthread_cond_*`.

## Control Flow

Attribute initialization writes simplified metadata into the target attr object, ignoring most real platform layout. Mutex initialization chooses a kind from null/default attrs or translated attr fields and stores an immovable sync object at a target-specific marker offset. First use of statically initialized mutexes/rwlocks/condvars compares target bytes to known libc initializer constants and lazily creates Miri sync metadata. Lock operations either acquire immediately, block the active thread on the relevant queue, return `EBUSY`/`EDEADLK`/`EPERM`, report UB, or stop for local deadlock according to mutex kind and ownership.

Rwlocks allow multiple readers unless write-locked and block writers while any lock is held. Condvars signal one waiter or broadcast by repeated signaling. `pthread_cond_wait` and `pthread_cond_timedwait` pair a condvar with a mutex, release/block/reacquire through Miri's condvar machinery, parse timespec deadlines, and return `ETIMEDOUT` on timeout. Destruction paths validate that objects are not locked or awaited, then write uninitialized bytes so double-destroy or use-after-destroy is caught.

## Dependencies

The file depends on Miri concurrency sync primitives, target libc layouts and constants, target OS detection, timeout clocks, timespec parsing, last-error/return scalar helpers, memory projection/read/write APIs, and machine sanity flags that ensure static initializer compatibility once per object kind.

## Integration Points

Unix foreign item dispatch delegates pthread synchronization APIs here across Linux, Android, FreeBSD, macOS, Solaris, and Illumos, with macOS-specific condition timeout variants still using the shared condvar implementation. The implementation integrates with Miri's data-race and immovable sync-object tracking so moving or overwriting live pthread objects can be diagnosed.

## Risks

The shim stores simplified metadata inside target pthread objects and relies on marker offsets that differ by OS, especially macOS offset 4 and Android prefix comparisons. Static initializer recognition must stay in sync with libc constants. Writing uninit on destroy can cause conservative false positives for some technically valid low-level patterns. Default and normal mutex semantics intentionally diagnose UB/deadlock differently. Timed waits using `CLOCK_REALTIME` require non-isolated access, while macOS lacks condattr clocks.

## Test and Build Signals

Build signals are successful Unix-target compilation with all libc layouts/constants present. Runtime signals include pthread mutex normal/default/errorcheck/recursive tests, static initializer first-use tests, moved/overwritten sync-object diagnostics, rwlock read/write blocking behavior, condvar signal/broadcast/wait/timedwait behavior, timeout clock validation, destroy/use-after-destroy diagnostics, and target-specific Android/macOS initializer handling.
