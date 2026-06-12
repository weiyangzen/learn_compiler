# Research: sources/rust-clippy/tests/ui/manual_let_else_match.rs

## Purpose
This Rust UI fixture validates Clippy `manual_let_else` behavior. It is intentionally shaped as a compact crate that exercises match expressions that can become let-else. The file contains 269 lines and uses inline UI expectation comments to bind diagnostics to specific source constructs.

## Important APIs/Data Structures
Important source items are the fixture-only APIs and data structures used to trigger or suppress the lint: single_match interactions, enum variants, tuple destructuring, irrefutable controls, and regression cases. These are not reusable library APIs; they are semantic probes for Clippy. The most relevant declarations seen in the file are:
- `fn f() -> Result<u32, u32> {`
- `fn g() -> Option<()> {`
- `fn h() -> (Option<()>, Option<()>) {`
- `enum Variant {`
- `fn build_enum() -> Variant {`
- `fn main() {}`
- `fn fire() {`
- `fn not_fire() {`
- `fn issue11579() {`
- `struct Issue9939<T> {`


## Control Flow
The control flow is fixture-oriented rather than application-oriented. `main` drives many of the expression-level lint cases and keeps otherwise unused examples reachable enough for UI checking; match expressions provide branch-sensitive examples and negative controls; if/else expressions encode both lint-positive idioms and safe counterexamples; loops are used where iterator or control-flow lints must distinguish manual patterns from valid imperative code.

## Dependencies
Dependencies and harness directives include:
- Only the Rust standard/core prelude and Clippy UI harness behavior are required.


## Integration Points
The integration point is Clippy's compiletest UI suite under `sources/rust-clippy/tests/ui`. The crate-level lint attributes select the lint under test, while `//~` annotations, `//@` directives, and revision annotations express expected stderr, rustfix, feature, or platform behavior. The fixture should remain self-contained and should not depend on broader project state beyond any listed `aux-build` crates.

## Risks
Key risks: moving examples can desynchronize `//~` expectation comments from emitted diagnostics.

## Test/Build Signals
Test/build signals are the Clippy UI annotations and crate attributes. Lints referenced in the file include `collapsible_else_if`, `let_unit_value`, `redundant_at_rest_pattern`, `manual_let_else`, `single_match_else`, `single_match`. The harness should compile the fixture, compare emitted diagnostics to `.stderr` expectations where present, and honor directives such as no-rustfix, check-pass, revisions, aux-build, bitwidth ignores, and stderr normalization. A useful local validation target would be the Clippy UI test for this path rather than a standalone binary run.

## Fixture Markers
Crate and harness markers observed near the top of the file:
- `#![allow(unused_braces, unused_variables, dead_code, irrefutable_let_patterns)]`
- `#![allow(`
- `#![warn(clippy::manual_let_else)]`
- `#![warn(clippy::single_match_else, clippy::single_match)]`

Additional source patterns detected:
- `lint expectation comments`
- `allow/expect attributes`
