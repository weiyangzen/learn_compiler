# Research: sources/rust-clippy/tests/ui/manual_ok_err.rs

## Purpose
This Rust UI fixture validates Clippy `manual_ok_err` behavior. It is intentionally shaped as a compact crate that exercises manual Result-to-Option conversion with ok/err. The file contains 193 lines and uses inline UI expectation comments to bind diagnostics to specific source constructs.

## Important APIs/Data Structures
Important source items are the fixture-only APIs and data structures used to trigger or suppress the lint: matches over Result, custom Neg type controls, address-of patterns, refs/mut refs, and issue regressions. These are not reusable library APIs; they are semantic probes for Clippy. The most relevant declarations seen in the file are:
- `fn funcall() -> Result<u32, &'static str> {`
- `fn main() {`
- `struct S;`
- `impl std::ops::Neg for S {`
- `fn neg(self) -> Self::Output {`
- `fn no_lint() {`
- `const fn cf(x: Result<u32, &'static str>) -> Option<u32> {`
- `fn issue14239() {`
- `struct Container {`
- `fn with_addr_of(x: &Container) -> Option<&bool> {`


## Control Flow
The control flow is fixture-oriented rather than application-oriented. `main` drives many of the expression-level lint cases and keeps otherwise unused examples reachable enough for UI checking; match expressions provide branch-sensitive examples and negative controls; if/else expressions encode both lint-positive idioms and safe counterexamples; loops are used where iterator or control-flow lints must distinguish manual patterns from valid imperative code; macro-expanded code checks whether diagnostics are emitted or suppressed according to span provenance.

## Dependencies
Dependencies and harness directives include:
- Only the Rust standard/core prelude and Clippy UI harness behavior are required.


## Integration Points
The integration point is Clippy's compiletest UI suite under `sources/rust-clippy/tests/ui`. The crate-level lint attributes select the lint under test, while `//~` annotations, `//@` directives, and revision annotations express expected stderr, rustfix, feature, or platform behavior. The fixture should remain self-contained and should not depend on broader project state beyond any listed `aux-build` crates.

## Risks
Key risks: moving examples can desynchronize `//~` expectation comments from emitted diagnostics; macro span handling is part of the contract, so simplifying macro calls can change lint behavior.

## Test/Build Signals
Test/build signals are the Clippy UI annotations and crate attributes. Lints referenced in the file include `manual_ok_err`, `redundant_pattern`, `needless_borrow`. The harness should compile the fixture, compare emitted diagnostics to `.stderr` expectations where present, and honor directives such as no-rustfix, check-pass, revisions, aux-build, bitwidth ignores, and stderr normalization. A useful local validation target would be the Clippy UI test for this path rather than a standalone binary run.

## Fixture Markers
Crate and harness markers observed near the top of the file:
- `#![warn(clippy::manual_ok_err)]`

Additional source patterns detected:
- `lint expectation comments`
- `macro expansion coverage`
- `allow/expect attributes`
