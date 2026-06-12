# Research: sources/rust/tests/ui/async-await/async-assoc-fn-anon-lifetimes.rs

## Purpose
This Rust UI test exercises async/await type checking, lowering, and borrow checking in `sources/rust/tests/ui/async-await/async-assoc-fn-anon-lifetimes.rs`. It is a compile-pass test whose source encodes the expected compiler behavior through inline annotations and crate directives.

## Important APIs and Data Structures
- Structs: `A`, `B`
- Functions: `assoc`, `nested`, `assoc2`, `nested_assoc`, `main`
- Impl blocks: `impl A<'_, '_>`

## Control Flow
- The test includes `main`, so the compiler checks a complete crate entry point even when no meaningful runtime path is expected.
- Async constructs are lowered to futures/coroutines, then checked for captures, lifetimes, sendness, drop behavior, or diagnostic quality depending on the surrounding code.
- The intended path is successful compilation; any new diagnostic or internal compiler error would be a regression signal.

## Dependencies
- Crate attributes: `#![allow(non_local_definitions)]`

## Integration Points
- Sits in the Rust compiler UI suite as coverage for async/await type checking, lowering, and borrow checking.
- Harness directives shape compilation: `//@ check-pass`; `//@ edition:2018`
- Relevant language/compiler subsystems: async/await syntax, impl Trait, borrow checker interactions, edition/feature gates.

## Risks
- Async lowering changes can shift inferred generator state, capture modes, drop order, or the spans attached to diagnostics.
- Borrow checking and trait inference regressions may appear as changed errors even when the source has no runtime behavior.

## Test and Build Signals
- No inline `//~` diagnostic annotations were found in the source.
- Compile directives present: `//@ check-pass`; `//@ edition:2018`
- Feature/attribute gates in source: `#![allow(non_local_definitions)]`
- The file is expected to compile successfully without running meaningful runtime assertions.

## Source Cues
- line 3: `// another. Note that `async fn` is different to `fn` here because the lifetimes`
- line 13: `impl A<'_, '_> {`
