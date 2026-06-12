# Research: sources/rust/tests/ui/async-await/async-block-control-flow-static-semantics.rs

## Purpose
This Rust UI test exercises async/await type checking, lowering, and borrow checking in `sources/rust/tests/ui/async-await/async-block-control-flow-static-semantics.rs`. It is a compile-fail or diagnostic-focused test whose source encodes the expected compiler behavior through inline annotations and crate directives.

## Important APIs and Data Structures
- Structs: `MyErr`
- Functions: `main`, `return_targets_async_block_not_fn`, `return_targets_async_block_not_async_fn`, `no_break_in_async_block`, `no_break_in_async_block_even_with_outer_loop`, `err`, `rethrow_targets_async_block_not_fn`, `rethrow_targets_async_block_not_async_fn`

## Control Flow
- The test includes `main`, so the compiler checks a complete crate entry point even when no meaningful runtime path is expected.
- Async constructs are lowered to futures/coroutines, then checked for captures, lifetimes, sendness, drop behavior, or diagnostic quality depending on the surrounding code.
- The intended control flow is primarily compile-time: annotated expressions or item definitions are expected to trigger specific diagnostics rather than execute successfully.

## Dependencies
- Imports: `use core::future::Future;`

## Integration Points
- Sits in the Rust compiler UI suite as coverage for async/await type checking, lowering, and borrow checking.
- Harness directives shape compilation: `//@ edition:2018`
- Relevant language/compiler subsystems: async/await syntax, associated type bindings, trait objects, pinning/futures polling, borrow checker interactions, edition/feature gates.

## Risks
- Async lowering changes can shift inferred generator state, capture modes, drop order, or the spans attached to diagnostics.
- Borrow checking and trait inference regressions may appear as changed errors even when the source has no runtime behavior.
- Expected diagnostics are part of the test contract; changing messages or spans may require deliberate test updates.

## Test and Build Signals
- Inline diagnostic annotations include 8 `ERROR` annotations.
- Compile directives present: `//@ edition:2018`
- The file is expected to fail or warn with diagnostics matching the inline annotations.

## Source Cues
- line 13: `//~^ ERROR mismatched types`
- line 1: `// Test that `async { .. }` blocks:`
