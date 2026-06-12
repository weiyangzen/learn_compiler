# Research: sources/rust/compiler/rustc_thread_pool/src/compile_fail/scope_join_bad.rs

## Purpose
Provides a compile-fail doctest proving scoped jobs cannot borrow local data that does not live long enough for the scope's spawned task.

## Important APIs/Data Structures
The snippet defines `bad_scope<F>(f: F) where F: FnOnce(&i32) + Send` and calls `rustc_thread_pool::scope`. Inside the scope, it creates `x` and spawns `s.spawn(|_| f(&x))`.

## Control Flow
The invalid path creates `x` inside the scope body and tries to borrow it from a spawned job. The compiler rejects this because spawned work may run after `x` would be dropped.

## Dependencies
Depends on `scope` lifetime bounds, closure capture analysis, and borrow checking. Expected error is `E0373`.

## Integration Points
Part of the compile-fail doctest suite for `Scope::spawn` lifetime safety. It complements runtime scope tests by checking static lifetime enforcement.

## Risks
The test depends on a specific diagnostic. If scope lifetimes are changed, this test protects against allowing stack references that do not outlive spawned jobs.

## Test/Build Signals
Doctest execution should fail with the expected lifetime error. Passing compile-fail output confirms scope spawn remains statically safe.
