# Research: sources/rust/tests/ui/async-await/await-ref-future.rs

## Purpose
This Rust UI test exercises async/await type checking, lowering, and borrow checking in `sources/rust/tests/ui/async-await/await-ref-future.rs`. It is a compile-fail or diagnostic-focused test whose source encodes the expected compiler behavior through inline annotations and crate directives.

## Important APIs and Data Structures
- Functions: `my_async_fn`, `foo`, `direct_ref_await`, `bar`, `dyn_ref_param`, `typed_let_binding`, `ref_param_borrowed_expr`, `double_ref_direct`, `double_ref_let`, `main`

## Control Flow
- The test includes `main`, so the compiler checks a complete crate entry point even when no meaningful runtime path is expected.
- Async constructs are lowered to futures/coroutines, then checked for captures, lifetimes, sendness, drop behavior, or diagnostic quality depending on the surrounding code.
- The intended control flow is primarily compile-time: annotated expressions or item definitions are expected to trigger specific diagnostics rather than execute successfully.

## Dependencies
- No explicit imports or auxiliary crates are visible; the test relies on the standard Rust prelude and compiler UI harness.

## Integration Points
- Sits in the Rust compiler UI suite as coverage for async/await type checking, lowering, and borrow checking.
- Harness directives shape compilation: `//@ edition:2021`
- Relevant language/compiler subsystems: async/await syntax, associated type bindings, trait objects, impl Trait, pinning/futures polling, borrow checker interactions, edition/feature gates.

## Risks
- Async lowering changes can shift inferred generator state, capture modes, drop order, or the spans attached to diagnostics.
- Borrow checking and trait inference regressions may appear as changed errors even when the source has no runtime behavior.
- Expected diagnostics are part of the test contract; changing messages or spans may require deliberate test updates.

## Test and Build Signals
- Inline diagnostic annotations include 8 `ERROR` annotations.
- Compile directives present: `//@ edition:2021`
- The file is expected to fail or warn with diagnostics matching the inline annotations.

## Source Cues
- line 10: `fut.await; //~ ERROR `&impl Future<Output = ()>` is not a future`
- line 6: `async fn my_async_fn() {}`
