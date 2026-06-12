# Research: sources/rust/tests/ui/async-await/async-fn/simple.rs

## Purpose
This Rust UI test exercises async function lowering, signature checking, and diagnostics in `sources/rust/tests/ui/async-await/async-fn/simple.rs`. It is a compile-pass test whose source encodes the expected compiler behavior through inline annotations and crate directives.

## Important APIs and Data Structures
- Functions: `foo`, `call_asyncly`, `main`

## Control Flow
- The test includes `main`, so the compiler checks a complete crate entry point even when no meaningful runtime path is expected.
- Async constructs are lowered to futures/coroutines, then checked for captures, lifetimes, sendness, drop behavior, or diagnostic quality depending on the surrounding code.
- The intended path is successful compilation; any new diagnostic or internal compiler error would be a regression signal.

## Dependencies
- Imports: `use std::ops::AsyncFn;`
- External crates: `block_on`
- Auxiliary builds named by directives: `block-on.rs`

## Integration Points
- Sits in the Rust compiler UI suite as coverage for async function lowering, signature checking, and diagnostics.
- Harness directives shape compilation: `//@ aux-build:block-on.rs`; `//@ edition: 2021`; `//@ build-pass`
- Relevant language/compiler subsystems: async/await syntax, associated type bindings, impl Trait, borrow checker interactions, edition/feature gates.

## Risks
- Async lowering changes can shift inferred generator state, capture modes, drop order, or the spans attached to diagnostics.
- Borrow checking and trait inference regressions may appear as changed errors even when the source has no runtime behavior.

## Test and Build Signals
- No inline `//~` diagnostic annotations were found in the source.
- Compile directives present: `//@ aux-build:block-on.rs`; `//@ edition: 2021`; `//@ build-pass`
- The file is expected to compile successfully without running meaningful runtime assertions.

## Source Cues
- line 9: `async fn foo() {}`
- line 11: `async fn call_asyncly(f: impl AsyncFn(i32) -> i32) -> i32 {`
- line 12: `f(1).await`
