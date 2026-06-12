# Research: sources/rust/library/std/src/sys/pal/unix/sync/mutex.rs

## Purpose
This file implements a pthread-backed mutex for Unix targets that do not use futex synchronization.

## Important APIs and Data Structures
`Mutex` wraps `libc::pthread_mutex_t` in `UnsafeCell`. APIs include `new`, `raw`, unsafe pinned `init`, unsafe `lock`, unsafe `try_lock`, and unsafe `unlock`. `AttrGuard` ensures pthread mutex attributes are destroyed.

## Control Flow
`init` creates pthread mutex attributes, sets the mutex type to `PTHREAD_MUTEX_NORMAL`, and initializes the mutex. `lock` calls `pthread_mutex_lock` and panics on nonzero errors to avoid relying on undefined behavior. `try_lock` returns whether `pthread_mutex_trylock` succeeded. `unlock` calls `pthread_mutex_unlock`. Drop destroys the mutex and tolerates target-specific `EINVAL` for never-used static initializers on AIX and DragonFly.

## Dependencies
The file depends on `cvt_nz`, `UnsafeCell`, `MaybeUninit`, `Pin`, `io::Error`, and libc pthread APIs.

## Integration Points
It is re-exported by `unix/sync/mod.rs` and used by pthread-backed standard mutexes and condition variables.

## Risks
The mutex must be pinned before `init`, and destroying a locked mutex is undefined behavior. The explicit `PTHREAD_MUTEX_NORMAL` setup avoids re-lock UB from default mutex behavior, but only if `init` is actually called where required.

## Test and Build Signals
No direct tests are present. Higher-level mutex tests validate behavior across targets.
