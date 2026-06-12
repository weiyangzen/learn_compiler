# Research: sources/rust/tests/ui/async-await/async-drop/open-drop-error.rs

## Purpose
This Rust UI test exercises async drop semantics, lowering, and diagnostics in `sources/rust/tests/ui/async-await/async-drop/open-drop-error.rs`. It is a compile-pass test whose source encodes the expected compiler behavior through inline annotations and crate directives.

## Important APIs and Data Structures
- Functions: `main`, `b`, `a`

## Control Flow
- The test includes `main`, so the compiler checks a complete crate entry point even when no meaningful runtime path is expected.
- The intended path is successful compilation; any new diagnostic or internal compiler error would be a regression signal.

## Dependencies
- Imports: `use std::mem::ManuallyDrop;`, `use std::{
    future::async_drop_in_place,
    pin::{pin, Pin},
};`
- Crate attributes: `#![feature(async_drop)]`, `#![allow(incomplete_features)]`

## Integration Points
- Sits in the Rust compiler UI suite as coverage for async drop semantics, lowering, and diagnostics.
- Harness directives shape compilation: `//@ compile-flags: -Zmir-enable-passes=+DataflowConstProp`; `//@ edition: 2021`; `//@ build-pass`
- Relevant language/compiler subsystems: associated type bindings, pinning/futures polling, borrow checker interactions, macros, edition/feature gates.

## Risks
- Async lowering changes can shift inferred generator state, capture modes, drop order, or the spans attached to diagnostics.
- Borrow checking and trait inference regressions may appear as changed errors even when the source has no runtime behavior.

## Test and Build Signals
- No inline `//~` diagnostic annotations were found in the source.
- Compile directives present: `//@ compile-flags: -Zmir-enable-passes=+DataflowConstProp`; `//@ edition: 2021`; `//@ build-pass`
- Feature/attribute gates in source: `#![feature(async_drop)]`; `#![allow(incomplete_features)]`
- The file is expected to compile successfully without running meaningful runtime assertions.

## Source Cues
- line 4: `#![feature(async_drop)]`
