# Research: sources/rust/tests/ui/coroutine/copy-fast-path-query-cycle.rs

## Purpose
This UI test provides coroutine/generator UI coverage for copy fast path query cycle. It is structured as UI compile behavior with implicit expectation file, so its value is in preserving the compiler behavior, diagnostics, or runtime result encoded by the source and its test directives.

## Important APIs/data structures
- Declared items: `fn with`, `fn fails`, `fn main`, `struct LayeredConnectHandler`, `trait ConnectMiddleware`, `trait ConnectHandler`, `impl ConnectHandler for LayeredConnectHandler`, `impl ConnectHandler for F where F: FnOnce()`, `impl ConnectMiddleware for F where F: FnOnce() -> Fut, Fut: Future<Output = ()> + Send,`.
- Notable attributes/features: none declared in this source.
- Test expectation surface: `UI compile behavior with implicit expectation file` with 0 inline diagnostic marker(s).

## Control flow
- Relevant execution/checking paths: `main` entry point, async/await path, match/branching behavior, trait resolution path.
- `main` is the local entry point used by run-pass tests or as a compact context for compile-time diagnostics.

## Dependencies
- `use std::future::Future`

## Integration points
- Runs as an individual Rust UI test source under the compiler test suite.
- Exercises coroutine syntax, generator lowering, trait obligations, layout, borrow checking, and drop elaboration.

## Risks
- The main risk is silent drift in compiler UI behavior if directives or expected diagnostics stop matching the source intent.

## Test/build signals
- Expected mode: UI compile behavior with implicit expectation file.
- No inline `//~` diagnostic markers were detected in the source body.
- Primary build signal is the Rust UI test harness compiling this file and comparing generated output with checked-in expectations.
