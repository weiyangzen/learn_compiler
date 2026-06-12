# Research: sources/rust/tests/ui/async-await/async-closures/moro-example.rs

## Purpose
This Rust UI test exercises async closure lowering, call trait inference, and borrow checking in `sources/rust/tests/ui/async-await/async-closures/moro-example.rs`. It is a compile-pass test whose source encodes the expected compiler behavior through inline annotations and crate directives.

## Important APIs and Data Structures
- Structs: `Scope`
- Functions: `spawn`, `scope_with_closure`, `go`, `main`
- Type aliases: `BoxFuture`, `ScopeRef`
- Associated types: `BoxFuture`, `ScopeRef`
- Impl blocks: `impl <'scope, 'env: 'scope> Scope<'scope, 'env>`

## Control Flow
- The test includes `main`, so the compiler checks a complete crate entry point even when no meaningful runtime path is expected.
- Async constructs are lowered to futures/coroutines, then checked for captures, lifetimes, sendness, drop behavior, or diagnostic quality depending on the surrounding code.
- Trait declarations, impl headers, and associated type projections create obligations that drive selection, normalization, and well-formedness checking.
- The intended path is successful compilation; any new diagnostic or internal compiler error would be a regression signal.

## Dependencies
- Imports: `use std::future::Future;`, `use std::pin::Pin;`, `use std::{marker::PhantomData, sync::Mutex};`

## Integration Points
- Sits in the Rust compiler UI suite as coverage for async closure lowering, call trait inference, and borrow checking.
- Harness directives shape compilation: `//@ check-pass`; `//@ edition: 2021`
- Relevant language/compiler subsystems: async/await syntax, async closures, associated type bindings, generic associated types, higher-ranked trait bounds, trait objects, impl Trait, pinning/futures polling.

## Risks
- Async lowering changes can shift inferred generator state, capture modes, drop order, or the spans attached to diagnostics.
- Borrow checking and trait inference regressions may appear as changed errors even when the source has no runtime behavior.

## Test and Build Signals
- No inline `//~` diagnostic annotations were found in the source.
- Compile directives present: `//@ check-pass`; `//@ edition: 2021`
- The file is expected to compile successfully without running meaningful runtime assertions.

## Source Cues
- line 30: `async fn go<'a>(value: &'a i32) {`
- line 8: `type BoxFuture<'a, T> = Pin<Box<dyn Future<Output = T> + Send + 'a>>;`
- line 16: `pub fn spawn(&'scope self, future: impl Future<Output = ()> + Send + 'scope) {`
- line 38: `scope_with_closure(closure).await;`
