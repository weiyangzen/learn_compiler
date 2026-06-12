# Research: sources/rust/tests/ui/async-await/async-drop/assign-incompatible-types.rs

## Purpose
This Rust UI test exercises async drop semantics, lowering, and diagnostics in `sources/rust/tests/ui/async-await/async-drop/assign-incompatible-types.rs`. It is a compile-pass test whose source encodes the expected compiler behavior through inline annotations and crate directives.

## Important APIs and Data Structures
- Functions: `main`

## Control Flow
- The test includes `main`, so the compiler checks a complete crate entry point even when no meaningful runtime path is expected.
- Async constructs are lowered to futures/coroutines, then checked for captures, lifetimes, sendness, drop behavior, or diagnostic quality depending on the surrounding code.
- The intended path is successful compilation; any new diagnostic or internal compiler error would be a regression signal.

## Dependencies
- Crate attributes: `#![feature(async_drop, gen_blocks)]`, `#![allow(incomplete_features)]`

## Integration Points
- Sits in the Rust compiler UI suite as coverage for async drop semantics, lowering, and diagnostics.
- Harness directives shape compilation: `//@ edition: 2024`; `//@ build-pass`
- Relevant language/compiler subsystems: async/await syntax, edition/feature gates.

## Risks
- Async lowering changes can shift inferred generator state, capture modes, drop order, or the spans attached to diagnostics.
- Borrow checking and trait inference regressions may appear as changed errors even when the source has no runtime behavior.
- The source is explicitly guarding against an internal compiler error or hang, so non-crashing behavior is part of the contract.

## Test and Build Signals
- No inline `//~` diagnostic annotations were found in the source.
- Compile directives present: `//@ edition: 2024`; `//@ build-pass`
- Feature/attribute gates in source: `#![feature(async_drop, gen_blocks)]`; `#![allow(incomplete_features)]`
- The file is expected to compile successfully without running meaningful runtime assertions.

## Source Cues
- line 4: `#![feature(async_drop, gen_blocks)]`
