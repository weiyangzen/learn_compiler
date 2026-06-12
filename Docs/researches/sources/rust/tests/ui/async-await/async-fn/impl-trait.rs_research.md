# Research: sources/rust/tests/ui/async-await/async-fn/impl-trait.rs

## Purpose
This Rust UI test exercises async function lowering, signature checking, and diagnostics in `sources/rust/tests/ui/async-await/async-fn/impl-trait.rs`. It is a compile-pass test whose source encodes the expected compiler behavior through inline annotations and crate directives.

## Important APIs and Data Structures
- Functions: `tait`, `foo`, `param`, `main`
- Type aliases: `Tait`

## Control Flow
- The test includes `main`, so the compiler checks a complete crate entry point even when no meaningful runtime path is expected.
- Async constructs are lowered to futures/coroutines, then checked for captures, lifetimes, sendness, drop behavior, or diagnostic quality depending on the surrounding code.
- The intended path is successful compilation; any new diagnostic or internal compiler error would be a regression signal.

## Dependencies
- Crate attributes: `#![feature(type_alias_impl_trait)]`

## Integration Points
- Sits in the Rust compiler UI suite as coverage for async function lowering, signature checking, and diagnostics.
- Harness directives shape compilation: `//@ edition:2018`; `//@ check-pass`
- Relevant language/compiler subsystems: async/await syntax, associated type bindings, impl Trait, edition/feature gates.

## Risks
- Async lowering changes can shift inferred generator state, capture modes, drop order, or the spans attached to diagnostics.
- Borrow checking and trait inference regressions may appear as changed errors even when the source has no runtime behavior.

## Test and Build Signals
- No inline `//~` diagnostic annotations were found in the source.
- Compile directives present: `//@ edition:2018`; `//@ check-pass`
- Feature/attribute gates in source: `#![feature(type_alias_impl_trait)]`
- The file is expected to compile successfully without running meaningful runtime assertions.

## Source Cues
- line 9: `|| async {}`
- line 6: `type Tait = impl AsyncFn();`
