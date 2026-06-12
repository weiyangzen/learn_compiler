# Research: sources/rust-clippy/tests/ui/let_underscore_untyped.rs

## Purpose
This Rust UI fixture validates Clippy `let_underscore_untyped` behavior. It is intentionally shaped as a compact crate that exercises underscore lets without type annotations where type erasure hides intent. The file contains 81 lines and uses inline UI expectation comments to bind diagnostics to specific source constructs.

## Important APIs/Data Structures
Important source items are the fixture-only APIs and data structures used to trigger or suppress the lint: generic returns, impl Trait, references, Result, Box<dyn Display>, futures, proc-macro spans, and async prototypes. These are not reusable library APIs; they are semantic probes for Clippy. The most relevant declarations seen in the file are:
- `fn a() -> u32 {`
- `fn b<T>(x: T) -> T {`
- `fn c() -> impl Display {`
- `fn d(x: &u32) -> &u32 {`
- `fn e() -> Result<u32, ()> {`
- `fn f() -> Box<dyn Display> {`
- `fn g() -> impl Fn() {`
- `fn dont_lint_proc_macro() {`
- `fn main() {`
- `async fn dont_lint_async_prototype(_: u8) {}`


## Control Flow
The control flow is fixture-oriented rather than application-oriented. `main` drives many of the expression-level lint cases and keeps otherwise unused examples reachable enough for UI checking; async functions or async blocks are included so the lint sees lowered Future/state-machine contexts; macro-expanded code checks whether diagnostics are emitted or suppressed according to span provenance.

## Dependencies
Dependencies and harness directives include:
- `use proc_macros::with_span`
- `use std::boxed::Box`
- `use std::fmt::Display`
- `use std::future::Future`
- `//@aux-build: proc_macros.rs`


## Integration Points
The integration point is Clippy's compiletest UI suite under `sources/rust-clippy/tests/ui`. The crate-level lint attributes select the lint under test, while `//~` annotations, `//@` directives, and revision annotations express expected stderr, rustfix, feature, or platform behavior. The fixture should remain self-contained and should not depend on broader project state beyond any listed `aux-build` crates.

## Risks
Key risks: moving examples can desynchronize `//~` expectation comments from emitted diagnostics; macro span handling is part of the contract, so simplifying macro calls can change lint behavior.

## Test/Build Signals
Test/build signals are the Clippy UI annotations and crate attributes. Lints referenced in the file include `let_underscore_untyped`. The harness should compile the fixture, compare emitted diagnostics to `.stderr` expectations where present, and honor directives such as no-rustfix, check-pass, revisions, aux-build, bitwidth ignores, and stderr normalization. A useful local validation target would be the Clippy UI test for this path rather than a standalone binary run.

## Fixture Markers
Crate and harness markers observed near the top of the file:
- `//@aux-build: proc_macros.rs`
- `#![allow(unused)]`
- `#![warn(clippy::let_underscore_untyped)]`

Additional source patterns detected:
- `lint expectation comments`
- `auxiliary test crates`
- `macro expansion coverage`
- `allow/expect attributes`
