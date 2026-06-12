# Research: sources/rust/library/std/src/thread/current.rs

## Purpose
This file manages the current thread handle and persistent Rust thread id stored in TLS. It supports `thread::current()`, `current_id()`, OS-id fallback, thread name lookup, and cleanup at thread teardown.

## Important APIs/Data Structures
Sentinel raw pointers `NONE`, `BUSY`, and `DESTROYED` encode current-handle state in `local_pointer! static CURRENT`. Nested module `id` stores `ThreadId` either in native TLS or split across pointer-sized local pointers. Public/internal APIs include `set_current`, `current_id`, `current_os_id`, `with_current_name`, `current_or_unnamed`, `current`, and `drop_current`.

## Control Flow
`set_current()` installs a spawned thread's handle if no current handle exists and enables TLS cleanup. `current()` returns a cloned handle from TLS or calls `init_current()`. `init_current()` guards against reentrancy with `BUSY`, creates an unnamed `Thread` if needed, enables cleanup, and stores the raw handle. `drop_current()` marks the slot destroyed and reconstructs/drops the raw `Thread`.

## Dependencies
It depends on `ThreadId`, `Thread`, `main_thread`, `ManuallyDrop`, pointer helpers, platform thread `current_os_id`, and `sys::thread_local::local_pointer` and guard support.

## Integration Points
`lifecycle::ThreadInit::init()` calls `set_current()` at spawned-thread startup. `functions::park` and `park_timeout` call `current()`. Runtime cleanup calls `drop_current()` through `thread/mod.rs` re-export.

## Risks
This code is allocator-sensitive: `current()` must not recurse through an allocator that calls `current()` again. Raw `Thread` pointers must be converted with `ManuallyDrop` to avoid refcount changes except where intended. After TLS destruction, public `current()` panics while `current_or_unnamed()` can still create a temporary handle for parking.

## Test/Build Signals
Thread tests cover current names, id uniqueness, OS id difference, parking, and cleanup-sensitive scoped behavior. Cross-target builds validate pointer-width split storage.
