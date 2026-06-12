# Research: sources/rust/tests/ui/async-await/async-fn-send-uses-nonsend.rs

## Purpose
This Rust UI test exercises async function lowering, signature checking, and diagnostics in `sources/rust/tests/ui/async-await/async-fn-send-uses-nonsend.rs`. It is a compile-pass test whose source encodes the expected compiler behavior through inline annotations and crate directives.

## Important APIs and Data Structures
- Functions: `non_sync`, `non_send`, `take_ref`, `fut`, `fut_arg`, `still_send`, `assert_send`, `pass_assert`

## Control Flow
- Async constructs are lowered to futures/coroutines, then checked for captures, lifetimes, sendness, drop behavior, or diagnostic quality depending on the surrounding code.
- The intended path is successful compilation; any new diagnostic or internal compiler error would be a regression signal.

## Dependencies
- Imports: `use std::{
    cell::RefCell,
    fmt::Debug,
    rc::Rc,
};`

## Integration Points
- Sits in the Rust compiler UI suite as coverage for async function lowering, signature checking, and diagnostics.
- Harness directives shape compilation: `//@ build-pass (FIXME(62277): could be check-pass?)`; `//@ edition:2018`; `//@ compile-flags: --crate-type lib`
- Relevant language/compiler subsystems: async/await syntax, associated type bindings, impl Trait, drop/destructor behavior, borrow checker interactions, macros, edition/feature gates.

## Risks
- Async lowering changes can shift inferred generator state, capture modes, drop order, or the spans attached to diagnostics.
- Borrow checking and trait inference regressions may appear as changed errors even when the source has no runtime behavior.
- The source is explicitly guarding against an internal compiler error or hang, so non-crashing behavior is part of the contract.

## Test and Build Signals
- No inline `//~` diagnostic annotations were found in the source.
- Compile directives present: `//@ build-pass (FIXME(62277): could be check-pass?)`; `//@ edition:2018`; `//@ compile-flags: --crate-type lib`
- The file is expected to compile successfully without running meaningful runtime assertions.

## Source Cues
- line 17: `async fn fut() {}`
- line 3: `//@ compile-flags: --crate-type lib`
- line 11: `fn non_sync() -> impl Debug { RefCell::new(()) }`
- line 22: `fut().await;`
