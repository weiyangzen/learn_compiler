# Research: sources/rust/tests/ui/async-await/async-drop/partly-dropped-tuple.rs

## Purpose
This Rust UI test exercises async drop semantics, lowering, and diagnostics in `sources/rust/tests/ui/async-await/async-drop/partly-dropped-tuple.rs`. It is a compile-pass test whose source encodes the expected compiler behavior through inline annotations and crate directives.

## Important APIs and Data Structures
- Functions: `move_part_await_return_rest_tuple`

## Control Flow
- Async constructs are lowered to futures/coroutines, then checked for captures, lifetimes, sendness, drop behavior, or diagnostic quality depending on the surrounding code.
- The intended path is successful compilation; any new diagnostic or internal compiler error would be a regression signal.

## Dependencies
- Crate attributes: `#![crate_type = "lib"]`, `#![allow(incomplete_features)]`, `#![feature(async_drop)]`

## Integration Points
- Sits in the Rust compiler UI suite as coverage for async drop semantics, lowering, and diagnostics.
- Harness directives shape compilation: `//@ edition: 2024`; `//@ build-pass`
- Relevant language/compiler subsystems: async/await syntax, drop/destructor behavior, macros, edition/feature gates.

## Risks
- Async lowering changes can shift inferred generator state, capture modes, drop order, or the spans attached to diagnostics.
- Borrow checking and trait inference regressions may appear as changed errors even when the source has no runtime behavior.

## Test and Build Signals
- No inline `//~` diagnostic annotations were found in the source.
- Compile directives present: `//@ edition: 2024`; `//@ build-pass`
- Feature/attribute gates in source: `#![crate_type = "lib"]`; `#![allow(incomplete_features)]`; `#![feature(async_drop)]`
- The file is expected to compile successfully without running meaningful runtime assertions.

## Source Cues
- line 5: `#![feature(async_drop)]`
- line 3: `#![crate_type = "lib"]`
- line 6: `async fn move_part_await_return_rest_tuple() -> Vec<usize> {`
