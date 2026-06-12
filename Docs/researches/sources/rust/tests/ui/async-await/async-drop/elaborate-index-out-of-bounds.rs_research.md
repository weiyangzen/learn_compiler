# Research: sources/rust/tests/ui/async-await/async-drop/elaborate-index-out-of-bounds.rs

## Purpose
This Rust UI test exercises async drop semantics, lowering, and diagnostics in `sources/rust/tests/ui/async-await/async-drop/elaborate-index-out-of-bounds.rs`. It is a compile-fail or diagnostic-focused test whose source encodes the expected compiler behavior through inline annotations and crate directives.

## Important APIs and Data Structures
- Structs: `HasIncompleteAsyncDrop`
- Functions: `fun`, `drop`
- Impl blocks: `impl Drop for HasIncompleteAsyncDrop`; `impl AsyncDrop for HasIncompleteAsyncDrop`

## Control Flow
- Async constructs are lowered to futures/coroutines, then checked for captures, lifetimes, sendness, drop behavior, or diagnostic quality depending on the surrounding code.
- The intended control flow is primarily compile-time: annotated expressions or item definitions are expected to trigger specific diagnostics rather than execute successfully.

## Dependencies
- Imports: `use core::future::AsyncDrop;`
- Crate attributes: `#![crate_type = "lib"]`, `#![allow(incomplete_features)]`, `#![feature(async_drop)]`

## Integration Points
- Sits in the Rust compiler UI suite as coverage for async drop semantics, lowering, and diagnostics.
- Harness directives shape compilation: `//@ edition: 2024`
- Relevant language/compiler subsystems: async/await syntax, associated type bindings, impl Trait, drop/destructor behavior, borrow checker interactions, edition/feature gates.

## Risks
- Async lowering changes can shift inferred generator state, capture modes, drop order, or the spans attached to diagnostics.
- Borrow checking and trait inference regressions may appear as changed errors even when the source has no runtime behavior.
- The source is explicitly guarding against an internal compiler error or hang, so non-crashing behavior is part of the contract.
- Expected diagnostics are part of the test contract; changing messages or spans may require deliberate test updates.

## Test and Build Signals
- Inline diagnostic annotations include 1 `ERROR` annotations.
- Compile directives present: `//@ edition: 2024`
- Feature/attribute gates in source: `#![crate_type = "lib"]`; `#![allow(incomplete_features)]`; `#![feature(async_drop)]`
- The file is expected to fail or warn with diagnostics matching the inline annotations.

## Source Cues
- line 15: `//~^ ERROR: not all trait items implemented, missing: `drop` [E0046]`
- line 5: `#![feature(async_drop)]`
- line 3: `#![crate_type = "lib"]`
- line 11: `impl Drop for HasIncompleteAsyncDrop {`
