# Research: sources/rust-clippy/tests/ui/manual_async_fn.rs

## Purpose
This Rust UI fixture validates Clippy `manual_async_fn` behavior. It is intentionally shaped as a compact crate that exercises functions returning impl Future by wrapping an async block. The file contains 181 lines and uses inline UI expectation comments to bind diagnostics to specific source constructs.

## Important APIs/Data Structures
Important source items are the fixture-only APIs and data structures used to trigger or suppress the lint: std/core Future paths, formatting variants, inherent impl methods, public APIs, unsafe/const controls, and already-async exclusions. These are not reusable library APIs; they are semantic probes for Clippy. The most relevant declarations seen in the file are:
- `fn fut() -> impl Future<Output = i32> {`
- `fn fut2() ->impl Future<Output = i32> {`
- `fn fut3()-> impl Future<Output = i32> {`
- `fn empty_fut() -> impl Future<Output = ()> {`
- `fn empty_fut2() ->impl Future<Output = ()> {`
- `fn empty_fut3()-> impl Future<Output = ()> {`
- `fn core_fut() -> impl core::future::Future<Output = i32> {`
- `fn has_other_stmts() -> impl core::future::Future<Output = i32> {`
- `fn not_fut() -> i32 {`
- `async fn already_async() -> impl Future<Output = i32> {`


## Control Flow
The control flow is fixture-oriented rather than application-oriented. `main` drives many of the expression-level lint cases and keeps otherwise unused examples reachable enough for UI checking; async functions or async blocks are included so the lint sees lowered Future/state-machine contexts; if/else expressions encode both lint-positive idioms and safe counterexamples; macro-expanded code checks whether diagnostics are emitted or suppressed according to span provenance.

## Dependencies
Dependencies and harness directives include:
- `use std::future::Future`
- `use std::future::Future`


## Integration Points
The integration point is Clippy's compiletest UI suite under `sources/rust-clippy/tests/ui`. The crate-level lint attributes select the lint under test, while `//~` annotations, `//@` directives, and revision annotations express expected stderr, rustfix, feature, or platform behavior. The fixture should remain self-contained and should not depend on broader project state beyond any listed `aux-build` crates.

## Risks
Key risks: moving examples can desynchronize `//~` expectation comments from emitted diagnostics; macro span handling is part of the contract, so simplifying macro calls can change lint behavior.

## Test/Build Signals
Test/build signals are the Clippy UI annotations and crate attributes. Lints referenced in the file include `manual_async_fn`, `needless_pub_self`, `needless_lifetimes`. The harness should compile the fixture, compare emitted diagnostics to `.stderr` expectations where present, and honor directives such as no-rustfix, check-pass, revisions, aux-build, bitwidth ignores, and stderr normalization. A useful local validation target would be the Clippy UI test for this path rather than a standalone binary run.

## Fixture Markers
Crate and harness markers observed near the top of the file:
- `#![warn(clippy::manual_async_fn)]`
- `#![allow(clippy::needless_pub_self, unused)]`

Additional source patterns detected:
- `lint expectation comments`
- `macro expansion coverage`
- `allow/expect attributes`
