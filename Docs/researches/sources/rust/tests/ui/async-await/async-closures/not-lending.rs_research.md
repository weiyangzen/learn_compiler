# Research: sources/rust/tests/ui/async-await/async-closures/not-lending.rs

## Purpose
This Rust UI test exercises async closure lowering, call trait inference, and borrow checking in `sources/rust/tests/ui/async-await/async-closures/not-lending.rs`. It is a compile-fail or diagnostic-focused test whose source encodes the expected compiler behavior through inline annotations and crate directives.

## Important APIs and Data Structures
- Functions: `main`

## Control Flow
- The test includes `main`, so the compiler checks a complete crate entry point even when no meaningful runtime path is expected.
- Async constructs are lowered to futures/coroutines, then checked for captures, lifetimes, sendness, drop behavior, or diagnostic quality depending on the surrounding code.
- The intended control flow is primarily compile-time: annotated expressions or item definitions are expected to trigger specific diagnostics rather than execute successfully.

## Dependencies
- External crates: `block_on`
- Auxiliary builds named by directives: `block-on.rs`

## Integration Points
- Sits in the Rust compiler UI suite as coverage for async closure lowering, call trait inference, and borrow checking.
- Harness directives shape compilation: `//@ aux-build:block-on.rs`; `//@ edition:2021`
- Relevant language/compiler subsystems: async/await syntax, async closures, associated type bindings, borrow checker interactions, edition/feature gates.

## Risks
- Async lowering changes can shift inferred generator state, capture modes, drop order, or the spans attached to diagnostics.
- Borrow checking and trait inference regressions may appear as changed errors even when the source has no runtime behavior.
- Expected diagnostics are part of the test contract; changing messages or spans may require deliberate test updates.

## Test and Build Signals
- Inline diagnostic annotations include 2 `ERROR` annotations.
- Compile directives present: `//@ aux-build:block-on.rs`; `//@ edition:2021`
- The file is expected to fail or warn with diagnostics matching the inline annotations.

## Source Cues
- line 13: `//~^ ERROR lifetime may not live long enough`
- line 6: `// Make sure that we can't make an async closure that evaluates to a self-borrow.`
- line 7: `// i.e. that the generator may reference captures, but the future's return type can't.`
