# Research: sources/rust/library/core/src/iter/sources/generator.rs

## Purpose
This file declares the unstable `iter!` builtin macro, which creates a closure returning an iterator by stepping a generator/coroutine to successive `yield` points.

## Important APIs/data structures
- `pub macro iter($($t:tt)*)` is marked `#[rustc_builtin_macro]`; the implementation is compiler-provided.
- The macro is gated by `iter_macro` and internally allows unstable `coroutines` and `iter_from_coroutine`.

## Control flow
The source file contains no Rust-side expansion logic. At compile time, the compiler builtin handles the token tree and produces the coroutine-to-iterator machinery described by the macro documentation.

## Dependencies
The macro conceptually depends on coroutine support and `iter::from_coroutine`, but those dependencies are expressed through attributes rather than direct imports.

## Integration points
`iter` is re-exported from `iter/sources.rs` and gives the iterator module a syntax-level source constructor. It integrates compiler coroutine lowering with the standard `Iterator` API.

## Risks
Because this is a compiler builtin, behavior must stay coordinated with rustc macro expansion and coroutine lowering. The public surface is unstable, so feature-gate tests and diagnostics are more important than ordinary unit behavior in this file.

## Test/build signals
Build signals include UI tests for `#![feature(iter_macro, coroutines)]`, examples that collect yielded values, and negative tests verifying the macro remains unavailable without the feature gate.
