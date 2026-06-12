# Research: sources/rust-clippy/clippy_lints/src/future_not_send.rs

## Purpose

`future_not_send.rs` checks functions returning opaque `Future` types whose future value does not implement `Send`, while tolerating generic futures whose sendness depends on top-level type parameters.

## Important APIs/Data Structures

The pass is `FutureNotSend`. The helper visitor `TyParamAtTopLevelVisitor` determines whether a failed `Send` obligation is rooted in a type parameter or allowed projection. The pass uses rustc obligation context and trait selection diagnostics.

## Control Flow

`check_fn` skips closures, obtains the function return type, recognizes opaque return aliases with explicit `Future` self bounds, then registers a `Send` bound obligation for the returned type. It evaluates obligations with ambiguity as errors. If every failure is a top-level generic-parameter `Send` obligation, the future is treated as acceptable; otherwise it emits notes from async-await obligation causes and missing trait implementations.

## Dependencies

Dependencies include `return_ty`, HIR function kinds, rustc opaque alias and future trait metadata, `Send` diagnostic item, inference context, `ObligationCtxt`, fulfillment errors, predicate/type visitors, and async await error-reporting helpers.

## Integration Points

This lint integrates into Clippy's late function pass as a nursery lint for async/library API compatibility. It relies on rustc's typed representation of async fn return futures rather than syntactic async detection alone.

## Risks

Risk lies in trait solver behavior and generic filtering. Overly strict obligation evaluation can warn on futures that callers can make `Send`, while overly broad generic allowances can miss unconditionally non-Send captured types wrapped around parameters.

## Test/Build Signals

Tests should cover async fns with `Rc`, `Arc`, generic parameters, associated projections, closures skipped, non-Future opaque returns, explicit impl Future returns, await diagnostics, and multi-threaded-runtime compatibility examples.
