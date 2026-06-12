# Research: sources/rust/tests/ui/async-await/async-drop/live-dead-storage3.rs

## Purpose
This Rust UI test exercises async drop semantics, lowering, and diagnostics in `sources/rust/tests/ui/async-await/async-drop/live-dead-storage3.rs`. It is a compile-pass test whose source encodes the expected compiler behavior through inline annotations and crate directives.

## Important APIs and Data Structures
- Traits: `Storage`, `StorageRequestReturnType`, `StorageRequest`
- Structs: `InMemoryStorage`, `User`, `SaveUser`
- Functions: `main`, `f`, `execute`, `save`, `run`
- Type aliases: `BoxFuture`, `Error`, `Output`
- Associated types: `BoxFuture`, `Error`, `Output`
- Impl blocks: `impl <'a> StorageRequest<InMemoryStorage> for SaveUser<'a>`; `impl Storage for InMemoryStorage`; `impl <'a> StorageRequestReturnType for SaveUser<'a>`; `impl <'dep> User<'dep>`

## Control Flow
- The test includes `main`, so the compiler checks a complete crate entry point even when no meaningful runtime path is expected.
- Async constructs are lowered to futures/coroutines, then checked for captures, lifetimes, sendness, drop behavior, or diagnostic quality depending on the surrounding code.
- Trait declarations, impl headers, and associated type projections create obligations that drive selection, normalization, and well-formedness checking.
- The intended path is successful compilation; any new diagnostic or internal compiler error would be a regression signal.

## Dependencies
- Crate attributes: `#![feature(async_drop)]`, `#![allow(incomplete_features)]`

## Integration Points
- Sits in the Rust compiler UI suite as coverage for async drop semantics, lowering, and diagnostics.
- Harness directives shape compilation: `//@ compile-flags: -Zlint-mir --crate-type lib`; `//@ edition:2024`; `//@ check-pass`
- Relevant language/compiler subsystems: async/await syntax, associated type bindings, generic associated types, higher-ranked trait bounds, trait objects, impl Trait, pinning/futures polling, borrow checker interactions.

## Risks
- Async lowering changes can shift inferred generator state, capture modes, drop order, or the spans attached to diagnostics.
- Borrow checking and trait inference regressions may appear as changed errors even when the source has no runtime behavior.
- The source is explicitly guarding against an internal compiler error or hang, so non-crashing behavior is part of the contract.

## Test and Build Signals
- No inline `//~` diagnostic annotations were found in the source.
- Compile directives present: `//@ compile-flags: -Zlint-mir --crate-type lib`; `//@ edition:2024`; `//@ check-pass`
- Feature/attribute gates in source: `#![feature(async_drop)]`; `#![allow(incomplete_features)]`
- The file is expected to compile successfully without running meaningful runtime assertions.

## Source Cues
- line 6: `#![feature(async_drop)]`
- line 2: `//@ compile-flags: -Zlint-mir --crate-type lib`
- line 26: `impl Storage for InMemoryStorage {`
- line 12: `run("").await`
