# Research: sources/rust/tests/ui/async-await/async-drop/auxiliary/async-drop-dep.rs

## Purpose
This Rust UI test exercises async drop semantics, lowering, and diagnostics in `sources/rust/tests/ui/async-await/async-drop/auxiliary/async-drop-dep.rs`. It is a compile-fail or diagnostic-focused test whose source encodes the expected compiler behavior through inline annotations and crate directives.

## Important APIs and Data Structures
- Structs: `HasDrop`, `MongoDrop`
- Functions: `drop`, `new`
- Impl blocks: `impl Drop for HasDrop`; `impl MongoDrop`; `impl Drop for MongoDrop`; `impl std::future::AsyncDrop for MongoDrop`

## Control Flow
- Async constructs are lowered to futures/coroutines, then checked for captures, lifetimes, sendness, drop behavior, or diagnostic quality depending on the surrounding code.

## Dependencies
- Crate attributes: `#![feature(async_drop)]`, `#![allow(incomplete_features)]`

## Integration Points
- Sits in the Rust compiler UI suite as coverage for async drop semantics, lowering, and diagnostics.
- Harness directives shape compilation: `//@ edition:2021`
- Relevant language/compiler subsystems: async/await syntax, associated type bindings, impl Trait, pinning/futures polling, drop/destructor behavior, borrow checker interactions, macros, edition/feature gates.
- This is an auxiliary crate/source used by sibling UI tests rather than a standalone diagnostic target.

## Risks
- Async lowering changes can shift inferred generator state, capture modes, drop order, or the spans attached to diagnostics.
- Borrow checking and trait inference regressions may appear as changed errors even when the source has no runtime behavior.

## Test and Build Signals
- No inline `//~` diagnostic annotations were found in the source.
- Compile directives present: `//@ edition:2021`
- Feature/attribute gates in source: `#![feature(async_drop)]`; `#![allow(incomplete_features)]`
- The absence of explicit diagnostics suggests the build signal is successful compilation or auxiliary-crate usability.

## Source Cues
- line 3: `#![feature(async_drop)]`
- line 7: `impl Drop for HasDrop{`
