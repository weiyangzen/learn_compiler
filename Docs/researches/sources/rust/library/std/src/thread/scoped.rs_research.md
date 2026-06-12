# Research: sources/rust/library/std/src/thread/scoped.rs

## Purpose
This file implements scoped threads, allowing spawned threads to borrow non-`'static` data while guaranteeing that all threads finish before the scope returns.

## Important APIs/Data Structures
`Scope<'scope, 'env>` stores shared `ScopeData` and invariant lifetime markers. `ScopedJoinHandle<'scope, T>` wraps `JoinInner<'scope, T>`. `ScopeData` tracks `num_running_threads`, whether a thread panicked, and the main thread handle used for parking/unparking.

## Control Flow
`scope(f)` creates `ScopeData`, runs `f` under `catch_unwind`, then parks the main thread until the running-thread counter reaches zero. `Scope::spawn()` delegates to `Builder::spawn_scoped()`. `spawn_scoped()` calls `lifecycle::spawn_unchecked()` with cloned scope data. When packets drop, `ScopeData::decrement_num_running_threads()` marks panics and unparks the main thread when the count reaches zero.

## Dependencies
It depends on `Builder`, `current_or_unnamed`, `JoinInner`, `spawn_unchecked`, `Thread`, `Arc`, atomics, panic catching/resuming, formatting, IO, and marker types.

## Integration Points
`thread/mod.rs` re-exports `scope`, `Scope`, and `ScopedJoinHandle`. `lifecycle::Packet` calls `ScopeData` decrement logic when scoped threads finish. Public `Builder` gains `spawn_scoped` through this file.

## Risks
Lifetime invariance is central to soundness; weakening it could allow scoped threads to outlive borrowed data. Counter overflow is handled by panic. Scope waits for thread main functions and joins, but docs note TLS destructors may still be running after scope return in some cases.

## Test/Build Signals
`thread/tests.rs` covers scoped drop-before-join ordering, NLL compilation behavior, and a Miri data-race regression. Rustdoc examples validate API usage.
