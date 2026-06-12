# Research: sources/rust/tests/ui/async-await/async-drop/deref-later-projection.rs

## Purpose
This Rust UI test exercises async drop semantics, lowering, and diagnostics in `sources/rust/tests/ui/async-await/async-drop/deref-later-projection.rs`. It is a compile-pass test whose source encodes the expected compiler behavior through inline annotations and crate directives.

## Important APIs and Data Structures
- Structs: `HasAsyncDrop`, `Holder`
- Functions: `drop`, `bar`
- Impl blocks: `impl Drop for HasAsyncDrop`; `impl AsyncDrop for HasAsyncDrop`

## Control Flow
- Async constructs are lowered to futures/coroutines, then checked for captures, lifetimes, sendness, drop behavior, or diagnostic quality depending on the surrounding code.
- The intended path is successful compilation; any new diagnostic or internal compiler error would be a regression signal.

## Dependencies
- Imports: `use std::{future::AsyncDrop, pin::Pin};`
- Crate attributes: `#![crate_type = "lib"]`, `#![feature(async_drop)]`, `#![allow(incomplete_features)]`

## Integration Points
- Sits in the Rust compiler UI suite as coverage for async drop semantics, lowering, and diagnostics.
- Harness directives shape compilation: `//@ compile-flags: -Zvalidate-mir`; `//@ build-pass`; `//@ edition:2021`
- Relevant language/compiler subsystems: async/await syntax, associated type bindings, impl Trait, pinning/futures polling, drop/destructor behavior, borrow checker interactions, edition/feature gates.

## Risks
- Async lowering changes can shift inferred generator state, capture modes, drop order, or the spans attached to diagnostics.
- Borrow checking and trait inference regressions may appear as changed errors even when the source has no runtime behavior.
- The source is explicitly guarding against an internal compiler error or hang, so non-crashing behavior is part of the contract.

## Test and Build Signals
- No inline `//~` diagnostic annotations were found in the source.
- Compile directives present: `//@ compile-flags: -Zvalidate-mir`; `//@ build-pass`; `//@ edition:2021`
- Feature/attribute gates in source: `#![crate_type = "lib"]`; `#![feature(async_drop)]`; `#![allow(incomplete_features)]`
- The file is expected to compile successfully without running meaningful runtime assertions.

## Source Cues
- line 6: `#![feature(async_drop)]`
- line 5: `#![crate_type = "lib"]`
- line 12: `impl Drop for HasAsyncDrop {`
