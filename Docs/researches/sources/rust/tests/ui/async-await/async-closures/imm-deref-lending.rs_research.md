# Research: sources/rust/tests/ui/async-await/async-closures/imm-deref-lending.rs

## Purpose
This Rust UI test exercises async closure lowering, call trait inference, and borrow checking in `sources/rust/tests/ui/async-await/async-closures/imm-deref-lending.rs`. It is a compile-pass test whose source encodes the expected compiler behavior through inline annotations and crate directives.

## Important APIs and Data Structures
- Structs: `FooS`
- Functions: `ref_inside_mut`, `mut_inside_ref`, `mut_ref_inside_mut`, `ref_inside_box`, `box_inside_ref`, `box_inside_box`, `main`

## Control Flow
- The test includes `main`, so the compiler checks a complete crate entry point even when no meaningful runtime path is expected.
- Async constructs are lowered to futures/coroutines, then checked for captures, lifetimes, sendness, drop behavior, or diagnostic quality depending on the surrounding code.
- The intended path is successful compilation; any new diagnostic or internal compiler error would be a regression signal.

## Dependencies
- Crate attributes: `#![feature(impl_trait_in_bindings)]`

## Integration Points
- Sits in the Rust compiler UI suite as coverage for async closure lowering, call trait inference, and borrow checking.
- Harness directives shape compilation: `//@ edition: 2021`; `//@ check-pass`
- Relevant language/compiler subsystems: async/await syntax, async closures, impl Trait, borrow checker interactions, edition/feature gates.

## Risks
- Async lowering changes can shift inferred generator state, capture modes, drop order, or the spans attached to diagnostics.
- Borrow checking and trait inference regressions may appear as changed errors even when the source has no runtime behavior.

## Test and Build Signals
- No inline `//~` diagnostic annotations were found in the source.
- Compile directives present: `//@ edition: 2021`; `//@ check-pass`
- Feature/attribute gates in source: `#![feature(impl_trait_in_bindings)]`
- The file is expected to compile successfully without running meaningful runtime assertions.

## Source Cues
- line 11: `let x: impl AsyncFn() = async move || {`
