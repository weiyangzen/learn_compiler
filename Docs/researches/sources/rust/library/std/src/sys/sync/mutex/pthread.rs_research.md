# Research: sources/rust/library/std/src/sys/sync/mutex/pthread.rs

## Purpose
`mutex/pthread.rs` implements a movable, const-initializable Rust mutex wrapper around non-movable pthread mutex objects. It lazily allocates and pins the platform mutex on first use.

## Important APIs/Data Structures
- `Mutex { inner: OnceBox<pal::Mutex> }`.
- `pal()` returns `Pin<&pal::Mutex>` after lazy allocation.
- `lock()`, unsafe `unlock()`, and `try_lock()` delegate to the PAL mutex.
- `Drop` takes and drops the allocated pthread mutex if initialized.

## Control Flow
The first operation calls `OnceBox::get_or_init` to allocate `pal::Mutex::new()` in a pinned box. Locking delegates to pthread PAL methods. Drop extracts the box with `take`, then uses `mem::forget` to avoid running a potentially unsupported destructor path for the pinned PAL wrapper after explicit cleanup expectations.

## Dependencies
- `crate::sys::pal::sync as pal`.
- `crate::sys::sync::OnceBox`.
- `Pin` and `mem::forget`.

## Integration Points
- Selected by `mutex/mod.rs` for Unix-family and TeeOS targets.
- `condvar/pthread.rs` uses `Mutex::pal()` to pass the native mutex to pthread condvar waits.

## Risks
- Lazy allocation must preserve native mutex address stability.
- Destroying or leaking the PAL mutex must match pthread lifecycle rules across platforms.
- Unsafe unlock assumes current-thread ownership.

## Test/Build Signals
- Pthread targets should run contention and try-lock tests.
- Condvar tests indirectly verify `pal()` compatibility with pthread condition waits.
