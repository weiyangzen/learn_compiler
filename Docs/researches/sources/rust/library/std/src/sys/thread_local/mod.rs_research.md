# Research: sources/rust/library/std/src/sys/thread_local/mod.rs

## Purpose
This file is the central selector and shared utility module for std's internal `thread_local!` implementation. It chooses among no-thread, native TLS, and OS-key TLS backends and exposes platform-specific destructor guard and key modules.

## Important APIs/Data Structures
It re-exports `thread_local_inner` plus backend storage types: `EagerStorage` and `LazyStorage` for native/no-thread targets, or `Storage` and `value_align` for OS-key targets. It defines nested modules `destructors`, `guard`, and `key`, plus helper `abort_on_dtor_unwind`.

## Control Flow
Top-level `cfg_select!` chooses `no_threads`, `native`, or `os`. The `destructors` module chooses native destructor registration strategy. The `guard` module chooses the per-platform mechanism that schedules destructor-list draining and runtime cleanup. The `key` module chooses the platform TLS key backend and usually pairs it with `racy::LazyKey`.

## Dependencies
This file depends on target cfgs and sibling modules under `sys/thread_local`. It also uses `rtabort!` to abort when destructors unwind.

## Integration Points
`thread/mod.rs` exposes this module through `thread::local_impl` for macro expansion. `thread/current.rs` uses `local_pointer!` and guard support. Platform runtimes call exported helpers such as Xous `destroy_tls`.

## Risks
The cfg matrix is broad; an incorrect selection can silently choose a backend with wrong destructor semantics. `abort_on_dtor_unwind` intentionally aborts rather than allowing unwinding across C ABI destructor boundaries.

## Test/Build Signals
Builds across target families are the primary signal for cfg correctness. Shared key tests, thread-local macro tests, and thread cleanup tests exercise selected implementations.
