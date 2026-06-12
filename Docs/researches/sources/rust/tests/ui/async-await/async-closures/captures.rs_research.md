# Research: sources/rust/tests/ui/async-await/async-closures/captures.rs

## Purpose
This Rust UI test exercises async closure lowering, call trait inference, and borrow checking in `sources/rust/tests/ui/async-await/async-closures/captures.rs`. It is a compile-pass test whose source encodes the expected compiler behavior through inline annotations and crate directives.

## Important APIs and Data Structures
- Structs: `Hello`
- Functions: `main`, `call`, `call_once`, `async_main`, `force_fnonce`

## Control Flow
- The test includes `main`, so the compiler checks a complete crate entry point even when no meaningful runtime path is expected.
- Async constructs are lowered to futures/coroutines, then checked for captures, lifetimes, sendness, drop behavior, or diagnostic quality depending on the surrounding code.
- The intended path is successful compilation; any new diagnostic or internal compiler error would be a regression signal.

## Dependencies
- External crates: `block_on`
- Auxiliary builds named by directives: `block-on.rs`

## Integration Points
- Sits in the Rust compiler UI suite as coverage for async closure lowering, call trait inference, and borrow checking.
- Harness directives shape compilation: `//@ aux-build:block-on.rs`; `//@ edition:2021`; `//@ run-pass`; `//@ check-run-results`
- Relevant language/compiler subsystems: async/await syntax, async closures, associated type bindings, impl Trait, drop/destructor behavior, borrow checker interactions, macros, edition/feature gates.

## Risks
- Async lowering changes can shift inferred generator state, capture modes, drop order, or the spans attached to diagnostics.
- Borrow checking and trait inference regressions may appear as changed errors even when the source has no runtime behavior.

## Test and Build Signals
- No inline `//~` diagnostic annotations were found in the source.
- Compile directives present: `//@ aux-build:block-on.rs`; `//@ edition:2021`; `//@ run-pass`; `//@ check-run-results`
- The file is expected to compile and run under the UI harness.

## Source Cues
- line 6: `// Same as miri's `tests/pass/async-closure-captures.rs`, keep in sync`
- line 14: `async fn call<T>(f: &impl AsyncFn() -> T) -> T {`
- line 15: `f().await`
