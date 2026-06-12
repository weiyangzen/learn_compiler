# Research: sources/rust-clippy/tests/ui/let_underscore_must_use.rs

## Purpose
This Rust UI fixture validates Clippy `let_underscore_must_use` behavior. It is intentionally shaped as a compact crate that exercises underscore bindings that discard #[must_use] values. The file contains 122 lines and uses inline UI expectation comments to bind diagnostics to specific source constructs.

## Important APIs/Data Structures
Important source items are the fixture-only APIs and data structures used to trigger or suppress the lint: functions, methods, Results, custom structs, associated functions, closures, and allowed unit-like controls. These are not reusable library APIs; they are semantic probes for Clippy. The most relevant declarations seen in the file are:
- `struct Foo {`
- `fn f() -> u32 {`
- `fn g() -> Result<u32, u32> {`
- `fn l<T>(x: T) -> T {`
- `fn h() -> u32 {`
- `struct S;`
- `impl S {`
- `pub fn f(&self) -> u32 {`
- `pub fn g(&self) -> Result<u32, u32> {`
- `fn k(&self) -> u32 {`


## Control Flow
The control flow is fixture-oriented rather than application-oriented. `main` drives many of the expression-level lint cases and keeps otherwise unused examples reachable enough for UI checking; if/else expressions encode both lint-positive idioms and safe counterexamples; loops are used where iterator or control-flow lints must distinguish manual patterns from valid imperative code; macro-expanded code checks whether diagnostics are emitted or suppressed according to span provenance.

## Dependencies
Dependencies and harness directives include:
- Only the Rust standard/core prelude and Clippy UI harness behavior are required.


## Integration Points
The integration point is Clippy's compiletest UI suite under `sources/rust-clippy/tests/ui`. The crate-level lint attributes select the lint under test, while `//~` annotations, `//@` directives, and revision annotations express expected stderr, rustfix, feature, or platform behavior. The fixture should remain self-contained and should not depend on broader project state beyond any listed `aux-build` crates.

## Risks
Key risks: moving examples can desynchronize `//~` expectation comments from emitted diagnostics; macro span handling is part of the contract, so simplifying macro calls can change lint behavior.

## Test/Build Signals
Test/build signals are the Clippy UI annotations and crate attributes. Lints referenced in the file include `let_underscore_must_use`, `unnecessary_wraps`. The harness should compile the fixture, compare emitted diagnostics to `.stderr` expectations where present, and honor directives such as no-rustfix, check-pass, revisions, aux-build, bitwidth ignores, and stderr normalization. A useful local validation target would be the Clippy UI test for this path rather than a standalone binary run.

## Fixture Markers
Crate and harness markers observed near the top of the file:
- `#![warn(clippy::let_underscore_must_use)]`
- `#![allow(clippy::unnecessary_wraps)]`

Additional source patterns detected:
- `lint expectation comments`
- `macro expansion coverage`
- `allow/expect attributes`
