# Research: sources/rust/tests/ui/async-await/async-with-closure.rs

## Purpose
This Rust UI test exercises async/await type checking, lowering, and borrow checking in `sources/rust/tests/ui/async-await/async-with-closure.rs`. It is a compile-pass test whose source encodes the expected compiler behavior through inline annotations and crate directives.

## Important APIs and Data Structures
- Traits: `MyClosure`
- Structs: `MyStream`
- Functions: `get_future`, `f`, `main`
- Type aliases: `Args`
- Associated types: `Args`
- Impl blocks: `impl <R> MyClosure for dyn FnMut() -> R where R: 'static`

## Control Flow
- The test includes `main`, so the compiler checks a complete crate entry point even when no meaningful runtime path is expected.
- Async constructs are lowered to futures/coroutines, then checked for captures, lifetimes, sendness, drop behavior, or diagnostic quality depending on the surrounding code.
- Trait declarations, impl headers, and associated type projections create obligations that drive selection, normalization, and well-formedness checking.
- The intended path is successful compilation; any new diagnostic or internal compiler error would be a regression signal.

## Dependencies
- No explicit imports or auxiliary crates are visible; the test relies on the standard Rust prelude and compiler UI harness.

## Integration Points
- Sits in the Rust compiler UI suite as coverage for async/await type checking, lowering, and borrow checking.
- Harness directives shape compilation: `//@ build-pass (FIXME(62277): could be check-pass?)`; `//@ edition:2018`
- Relevant language/compiler subsystems: async/await syntax, associated type bindings, trait objects, macros, edition/feature gates.

## Risks
- Async lowering changes can shift inferred generator state, capture modes, drop order, or the spans attached to diagnostics.
- Borrow checking and trait inference regressions may appear as changed errors even when the source has no runtime behavior.

## Test and Build Signals
- No inline `//~` diagnostic annotations were found in the source.
- Compile directives present: `//@ build-pass (FIXME(62277): could be check-pass?)`; `//@ edition:2018`
- The file is expected to compile successfully without running meaningful runtime assertions.

## Source Cues
- line 17: `async fn get_future<C: ?Sized + MyClosure>(_stream: MyStream<C>) {}`
- line 5: `type Args;`
- line 21: `get_future(messages).await;`
