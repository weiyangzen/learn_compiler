# Research: sources/rust-clippy/tests/ui/manual_clamp.rs

## Purpose
This Rust UI fixture validates Clippy `manual_clamp` behavior. It is intentionally shaped as a compact crate that exercises manual min/max clamping patterns replaceable by clamp. The file contains 554 lines and uses inline UI expectation comments to bind diagnostics to specific source constructs.

## Important APIs/Data Structures
Important source items are the fixture-only APIs and data structures used to trigger or suppress the lint: if chains, cmp::min/max aliases, const contexts, reversed bounds, NaN-sensitive controls, and MSRV gates. These are not reusable library APIs; they are semantic probes for Clippy. The most relevant declarations seen in the file are:
- `fn main() {`
- `fn const_main() {`
- `fn no_lint() {`
- `fn dont_tell_me_what_to_do() {`
- `fn cmp_min_max(input: i32) -> i32 {`
- `fn msrv_1_49() {`
- `fn msrv_1_50() {`
- `const fn _const() {`


## Control Flow
The control flow is fixture-oriented rather than application-oriented. `main` drives many of the expression-level lint cases and keeps otherwise unused examples reachable enough for UI checking; match expressions provide branch-sensitive examples and negative controls; if/else expressions encode both lint-positive idioms and safe counterexamples; loops are used where iterator or control-flow lints must distinguish manual patterns from valid imperative code.

## Dependencies
Dependencies and harness directives include:
- `use std::cmp::{max as cmp_max, min as cmp_min}`


## Integration Points
The integration point is Clippy's compiletest UI suite under `sources/rust-clippy/tests/ui`. The crate-level lint attributes select the lint under test, while `//~` annotations, `//@` directives, and revision annotations express expected stderr, rustfix, feature, or platform behavior. The fixture should remain self-contained and should not depend on broader project state beyond any listed `aux-build` crates.

## Risks
Key risks: moving examples can desynchronize `//~` expectation comments from emitted diagnostics; MSRV comments mean lint availability and suggestions are version-sensitive.

## Test/Build Signals
Test/build signals are the Clippy UI annotations and crate attributes. Lints referenced in the file include `manual_clamp`, `unnecessary_operation`, `no_effect`, `if_same_then_else`, `needless_match`, `msrv`. The harness should compile the fixture, compare emitted diagnostics to `.stderr` expectations where present, and honor directives such as no-rustfix, check-pass, revisions, aux-build, bitwidth ignores, and stderr normalization. A useful local validation target would be the Clippy UI test for this path rather than a standalone binary run.

## Fixture Markers
Crate and harness markers observed near the top of the file:
- `#![warn(clippy::manual_clamp)]`
- `#![allow(`

Additional source patterns detected:
- `lint expectation comments`
- `MSRV configuration comments`
- `allow/expect attributes`
