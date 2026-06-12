# Research: sources/rust/tests/ui/async-await/async-drop/open-drop-error2.rs

## Purpose
This Rust UI test exercises async drop semantics, lowering, and diagnostics in `sources/rust/tests/ui/async-await/async-drop/open-drop-error2.rs`. It is a compile-fail or diagnostic-focused test whose source encodes the expected compiler behavior through inline annotations and crate directives.

## Important APIs and Data Structures
- Functions: `wrong`, `weird`

## Control Flow
- The intended control flow is primarily compile-time: annotated expressions or item definitions are expected to trigger specific diagnostics rather than execute successfully.

## Dependencies
- Imports: `use std::future::{Future, async_drop_in_place};`, `use std::pin::pin;`, `use std::task::Context;`
- Crate attributes: `#![feature(async_drop)]`, `#![allow(incomplete_features)]`

## Integration Points
- Sits in the Rust compiler UI suite as coverage for async drop semantics, lowering, and diagnostics.
- Harness directives shape compilation: `//@compile-flags: -Zvalidate-mir -Zinline-mir=yes --crate-type=lib`
- Relevant language/compiler subsystems: associated type bindings, impl Trait, pinning/futures polling, borrow checker interactions, macros, edition/feature gates.

## Risks
- Async lowering changes can shift inferred generator state, capture modes, drop order, or the spans attached to diagnostics.
- Borrow checking and trait inference regressions may appear as changed errors even when the source has no runtime behavior.
- Expected diagnostics are part of the test contract; changing messages or spans may require deliberate test updates.

## Test and Build Signals
- Inline diagnostic annotations include 1 `ERROR` annotations.
- Compile directives present: `//@compile-flags: -Zvalidate-mir -Zinline-mir=yes --crate-type=lib`
- Feature/attribute gates in source: `#![feature(async_drop)]`; `#![allow(incomplete_features)]`
- The file is expected to fail or warn with diagnostics matching the inline annotations.

## Source Cues
- line 11: `//~^ ERROR: the size for values of type `str` cannot be known at compilation time`
- line 3: `#![feature(async_drop)]`
- line 10: `fn wrong() -> impl Sized {`
