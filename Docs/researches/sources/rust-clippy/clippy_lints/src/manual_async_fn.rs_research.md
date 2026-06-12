# Research: sources/rust-clippy/clippy_lints/src/manual_async_fn.rs

## Purpose
Implements `MANUAL_ASYNC_FN`, detecting functions that manually return `impl Future<Output = T>` by returning a single async block and suggesting `async fn`.

## Important APIs/Data Structures
The pass uses `future_trait_ref`, `future_output_ty`, `captures_all_lifetimes`, `desugared_async_block`, and `suggested_ret`. It works with `FnKind`, `FnDecl`, `OpaqueTy`, `TraitRef`, closure/coroutine HIR nodes, and return type spans.

## Control Flow
`check_fn` ignores already-async functions, then checks the return type is an opaque `impl Future` with an `Output` constraint. It verifies the opaque captures all function lifetimes, the body is a single async block, and the function node can provide a visibility span. The suggestion rewrites the function header to add `async`, changes or removes the return type, and replaces the outer async block with its body.

## Dependencies
Uses Rust HIR function/coroutine desugaring details, lifetime capture queries, source text helpers, and span positioning around `->`.

## Integration Points
Runs through the late lint `check_fn` hook, covering free functions and impl items where visibility span data is available.

## Risks
The lint is tightly coupled to HIR async-block desugaring and opaque lifetime capture behavior. It avoids cases that do not capture all lifetimes because `async fn` capture semantics differ.

## Test/Build Signals
Tests should cover free and impl functions, unit and non-unit outputs, lifetime captures, non-single-expression bodies, visibility forms, and expansion suppression.
