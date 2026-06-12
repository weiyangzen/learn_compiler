# Research: sources/rust-clippy/tests/ui/manual_rem_euclid.rs

## Purpose
This Rust UI fixture validates Clippy `manual_rem_euclid` behavior. It is intentionally shaped as a compact crate that exercises manual positive modulo normalization. The file contains 90 lines and uses inline UI expectation comments to bind diagnostics to specific source constructs.

## Important APIs/Data Structures
Important source items are the fixture-only APIs and data structures used to trigger or suppress the lint: ((x % m) + m) % m forms, helper functions, proc macros, inline macros, and MSRV gates. These are not reusable library APIs; they are semantic probes for Clippy. The most relevant declarations seen in the file are:
- `fn main() {`
- `pub fn rem_euclid_4(num: i32) -> i32 {`
- `pub const fn const_rem_euclid_4(num: i32) -> i32 {`
- `pub fn msrv_1_37() {`
- `pub fn msrv_1_38() {`
- `pub const fn msrv_1_51() {`
- `pub const fn msrv_1_52() {`


## Control Flow
The control flow is fixture-oriented rather than application-oriented. `main` drives many of the expression-level lint cases and keeps otherwise unused examples reachable enough for UI checking; if/else expressions encode both lint-positive idioms and safe counterexamples; loops are used where iterator or control-flow lints must distinguish manual patterns from valid imperative code; macro-expanded code checks whether diagnostics are emitted or suppressed according to span provenance.

## Dependencies
Dependencies and harness directives include:
- `use proc_macros::{external, inline_macros}`
- `//@aux-build:proc_macros.rs`


## Integration Points
The integration point is Clippy's compiletest UI suite under `sources/rust-clippy/tests/ui`. The crate-level lint attributes select the lint under test, while `//~` annotations, `//@` directives, and revision annotations express expected stderr, rustfix, feature, or platform behavior. The fixture should remain self-contained and should not depend on broader project state beyond any listed `aux-build` crates.

## Risks
Key risks: moving examples can desynchronize `//~` expectation comments from emitted diagnostics; MSRV comments mean lint availability and suggestions are version-sensitive; macro span handling is part of the contract, so simplifying macro calls can change lint behavior.

## Test/Build Signals
Test/build signals are the Clippy UI annotations and crate attributes. Lints referenced in the file include `manual_rem_euclid`, `let_with_type_underscore`, `msrv`. The harness should compile the fixture, compare emitted diagnostics to `.stderr` expectations where present, and honor directives such as no-rustfix, check-pass, revisions, aux-build, bitwidth ignores, and stderr normalization. A useful local validation target would be the Clippy UI test for this path rather than a standalone binary run.

## Fixture Markers
Crate and harness markers observed near the top of the file:
- `//@aux-build:proc_macros.rs`
- `#![warn(clippy::manual_rem_euclid)]`
- `#![allow(clippy::let_with_type_underscore)]`

Additional source patterns detected:
- `lint expectation comments`
- `MSRV configuration comments`
- `auxiliary test crates`
- `macro expansion coverage`
- `allow/expect attributes`
