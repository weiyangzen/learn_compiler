# Research: sources/rust/tests/ui/async-await/drop-live-upvar-2.rs

## Purpose
This Rust UI test exercises async/await type checking, lowering, and borrow checking in `sources/rust/tests/ui/async-await/drop-live-upvar-2.rs`. It is a compile-fail or diagnostic-focused test whose source encodes the expected compiler behavior through inline annotations and crate directives.

## Important APIs and Data Structures
- Structs: `Droppy`
- Functions: `drop`, `main`
- Impl blocks: `impl <#[may_dangle] T> Drop for Droppy<T>`; `impl <T> Drop for Droppy<T>`

## Control Flow
- The test includes `main`, so the compiler checks a complete crate entry point even when no meaningful runtime path is expected.
- Async constructs are lowered to futures/coroutines, then checked for captures, lifetimes, sendness, drop behavior, or diagnostic quality depending on the surrounding code.

## Dependencies
- Crate attributes: `#![feature(dropck_eyepatch)]`

## Integration Points
- Sits in the Rust compiler UI suite as coverage for async/await type checking, lowering, and borrow checking.
- Harness directives shape compilation: `//@ revisions: may_dangle may_not_dangle`; `//@[may_dangle] check-pass`; `//@ edition: 2018`
- Relevant language/compiler subsystems: async/await syntax, associated type bindings, drop/destructor behavior, borrow checker interactions, edition/feature gates.

## Risks
- Async lowering changes can shift inferred generator state, capture modes, drop order, or the spans attached to diagnostics.
- Borrow checking and trait inference regressions may appear as changed errors even when the source has no runtime behavior.

## Test and Build Signals
- No inline `//~` diagnostic annotations were found in the source.
- Compile directives present: `//@ revisions: may_dangle may_not_dangle`; `//@[may_dangle] check-pass`; `//@ edition: 2018`
- Feature/attribute gates in source: `#![feature(dropck_eyepatch)]`
- The absence of explicit diagnostics suggests the build signal is successful compilation or auxiliary-crate usability.

## Source Cues
- line 32: `//[may_not_dangle]~^ ERROR `y` does not live long enough`
- line 33: `fut = async {`
