# Research: sources/rust/tests/ui/async-await/async-fn/higher-ranked-async-fn.rs

## Purpose
This Rust UI test exercises async function lowering, signature checking, and diagnostics in `sources/rust/tests/ui/async-await/async-fn/higher-ranked-async-fn.rs`. It is a compile-pass test whose source encodes the expected compiler behavior through inline annotations and crate directives.

## Important APIs and Data Structures
- Functions: `f`, `func`, `main`

## Control Flow
- The test includes `main`, so the compiler checks a complete crate entry point even when no meaningful runtime path is expected.
- Async constructs are lowered to futures/coroutines, then checked for captures, lifetimes, sendness, drop behavior, or diagnostic quality depending on the surrounding code.
- The intended path is successful compilation; any new diagnostic or internal compiler error would be a regression signal.

## Dependencies
- Imports: `use std::future::Future;`
- External crates: `block_on`
- Auxiliary builds named by directives: `block-on.rs`

## Integration Points
- Sits in the Rust compiler UI suite as coverage for async function lowering, signature checking, and diagnostics.
- Harness directives shape compilation: `//@ aux-build:block-on.rs`; `//@ edition:2018`; `//@ revisions: current next`; `//@ ignore-compare-mode-next-solver (explicit revisions)`; `//@[next] compile-flags: -Znext-solver`; `//@ build-pass (since it ICEs during mono)`
- Relevant language/compiler subsystems: async/await syntax, associated type bindings, higher-ranked trait bounds, pinning/futures polling, borrow checker interactions, edition/feature gates.

## Risks
- Async lowering changes can shift inferred generator state, capture modes, drop order, or the spans attached to diagnostics.
- Borrow checking and trait inference regressions may appear as changed errors even when the source has no runtime behavior.
- The source is explicitly guarding against an internal compiler error or hang, so non-crashing behavior is part of the contract.

## Test and Build Signals
- No inline `//~` diagnostic annotations were found in the source.
- Compile directives present: `//@ aux-build:block-on.rs`; `//@ edition:2018`; `//@ revisions: current next`; `//@ ignore-compare-mode-next-solver (explicit revisions)`; `//@[next] compile-flags: -Znext-solver`; `//@ build-pass (since it ICEs during mono)`
- The file is expected to compile successfully without running meaningful runtime assertions.

## Source Cues
- line 12: `async fn f(arg: &i32) {}`
- line 19: `f(&x).await;`
