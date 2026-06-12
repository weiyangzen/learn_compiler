# Research: sources/rust/tests/ui/async-await/async-fn-nonsend.rs

## Purpose
This Rust UI test exercises async function lowering, signature checking, and diagnostics in `sources/rust/tests/ui/async-await/async-fn-nonsend.rs`. It is a compile-fail or diagnostic-focused test whose source encodes the expected compiler behavior through inline annotations and crate directives.

## Important APIs and Data Structures
- Functions: `non_sync`, `non_send`, `take_ref`, `fut`, `fut_arg`, `local_dropped_before_await`, `non_send_temporary_in_match`, `get_formatter`, `non_sync_with_method_call`, `non_sync_with_method_call_panic`

## Control Flow
- Async constructs are lowered to futures/coroutines, then checked for captures, lifetimes, sendness, drop behavior, or diagnostic quality depending on the surrounding code.
- The intended control flow is primarily compile-time: annotated expressions or item definitions are expected to trigger specific diagnostics rather than execute successfully.

## Dependencies
- Imports: `use std::{cell::RefCell, fmt::Debug, rc::Rc};`

## Integration Points
- Sits in the Rust compiler UI suite as coverage for async function lowering, signature checking, and diagnostics.
- Harness directives shape compilation: `//@ edition:2018`; `//@ compile-flags: --crate-type lib`
- Relevant language/compiler subsystems: async/await syntax, associated type bindings, impl Trait, drop/destructor behavior, borrow checker interactions, macros, edition/feature gates.

## Risks
- Async lowering changes can shift inferred generator state, capture modes, drop order, or the spans attached to diagnostics.
- Borrow checking and trait inference regressions may appear as changed errors even when the source has no runtime behavior.
- The source is explicitly guarding against an internal compiler error or hang, so non-crashing behavior is part of the contract.
- Expected diagnostics are part of the test contract; changing messages or spans may require deliberate test updates.

## Test and Build Signals
- Inline diagnostic annotations include 2 `ERROR` annotations.
- Compile directives present: `//@ edition:2018`; `//@ compile-flags: --crate-type lib`
- The file is expected to fail or warn with diagnostics matching the inline annotations.

## Source Cues
- line 69: `//~^ ERROR future cannot be sent between threads safely`
- line 16: `async fn fut() {}`
- line 2: `//@ compile-flags: --crate-type lib`
- line 6: `fn non_sync() -> impl Debug {`
- line 20: `async fn local_dropped_before_await() {`
