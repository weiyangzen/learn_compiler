# Research: sources/rust/compiler/rustc_thread_pool/tests/simple_panic.rs

## Purpose
This integration test verifies that a panic in one side of `rustc_thread_pool::join` propagates to the caller.

## Important APIs/Data Structures
The test uses the crate-level `join` function and Rust's `#[should_panic(expected = "...")]` test attribute.

## Control Flow
`simple_panic` calls `join` with one no-op closure and one closure that panics with `should panic`. The test harness expects that panic to escape the `join` call.

## Dependencies
The only runtime dependency is `rustc_thread_pool::join`.

## Integration Points
This checks join's panic propagation and unwind coordination with worker execution. It complements spawn panic-handler tests, which route panics differently for asynchronous tasks.

## Risks
If join swallowed panics, resumed the wrong payload, or converted the panic into a handler-only event, this test would fail. It does not check behavior when both closures panic.

## Test/Build Signals
Passing this test signals synchronous `join` preserves ordinary panic semantics at the caller boundary.
