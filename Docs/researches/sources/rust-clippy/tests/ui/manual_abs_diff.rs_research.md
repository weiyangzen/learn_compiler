# Research: sources/rust-clippy/tests/ui/manual_abs_diff.rs

## Purpose
This Rust UI fixture validates Clippy `manual_abs_diff` behavior. It is intentionally shaped as a compact crate that exercises manual absolute-difference expressions that can use abs_diff. The file contains 125 lines and uses inline UI expectation comments to bind diagnostics to specific source constructs.

## Important APIs/Data Structures
Important source items are the fixture-only APIs and data structures used to trigger or suppress the lint: if/else subtraction pairs, Duration, references, non-primitive Sub types, and fixability boundaries. These are not reusable library APIs; they are semantic probes for Clippy. The most relevant declarations seen in the file are:
- `fn main() {`
- `fn fixme() {`
- `fn non_primitive_ty() {`
- `struct S(i32);`
- `impl std::ops::Sub for S {`
- `fn sub(self, rhs: Self) -> Self::Output {`
- `fn issue15254(a: &usize, b: &usize) -> usize {`


## Control Flow
The control flow is fixture-oriented rather than application-oriented. `main` drives many of the expression-level lint cases and keeps otherwise unused examples reachable enough for UI checking; if/else expressions encode both lint-positive idioms and safe counterexamples; loops are used where iterator or control-flow lints must distinguish manual patterns from valid imperative code.

## Dependencies
Dependencies and harness directives include:
- `use std::time::Duration`


## Integration Points
The integration point is Clippy's compiletest UI suite under `sources/rust-clippy/tests/ui`. The crate-level lint attributes select the lint under test, while `//~` annotations, `//@` directives, and revision annotations express expected stderr, rustfix, feature, or platform behavior. The fixture should remain self-contained and should not depend on broader project state beyond any listed `aux-build` crates.

## Risks
Key risks: moving examples can desynchronize `//~` expectation comments from emitted diagnostics.

## Test/Build Signals
Test/build signals are the Clippy UI annotations and crate attributes. Lints referenced in the file include `manual_abs_diff`, `implicit_saturating_sub`. The harness should compile the fixture, compare emitted diagnostics to `.stderr` expectations where present, and honor directives such as no-rustfix, check-pass, revisions, aux-build, bitwidth ignores, and stderr normalization. A useful local validation target would be the Clippy UI test for this path rather than a standalone binary run.

## Fixture Markers
Crate and harness markers observed near the top of the file:
- `#![warn(clippy::manual_abs_diff)]`

Additional source patterns detected:
- `lint expectation comments`
- `allow/expect attributes`
