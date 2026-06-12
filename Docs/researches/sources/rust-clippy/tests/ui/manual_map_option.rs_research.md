# Research: sources/rust-clippy/tests/ui/manual_map_option.rs

## Purpose
This Rust UI fixture validates Clippy `manual_map` behavior. It is intentionally shaped as a compact crate that exercises manual Option mapping through match/if-let branches. The file contains 249 lines and uses inline UI expectation comments to bind diagnostics to specific source constructs.

## Important APIs/Data Structures
Important source items are the fixture-only APIs and data structures used to trigger or suppress the lint: Some transformation patterns, Result controls, methods, async functions, move/borrow cases, and closure extraction. These are not reusable library APIs; they are semantic probes for Clippy. The most relevant declarations seen in the file are:
- `fn main() {`
- `fn f1() -> Result<(), ()> {`
- `struct S1 {`
- `impl S1 {`
- `fn f(self) -> Option<(String, u32)> {`
- `async fn f2(x: u32) -> u32 {`
- `async fn f3() {`
- `const fn f4() {`


## Control Flow
The control flow is fixture-oriented rather than application-oriented. `main` drives many of the expression-level lint cases and keeps otherwise unused examples reachable enough for UI checking; async functions or async blocks are included so the lint sees lowered Future/state-machine contexts; match expressions provide branch-sensitive examples and negative controls; if/else expressions encode both lint-positive idioms and safe counterexamples; loops are used where iterator or control-flow lints must distinguish manual patterns from valid imperative code.

## Dependencies
Dependencies and harness directives include:
- Only the Rust standard/core prelude and Clippy UI harness behavior are required.


## Integration Points
The integration point is Clippy's compiletest UI suite under `sources/rust-clippy/tests/ui`. The crate-level lint attributes select the lint under test, while `//~` annotations, `//@` directives, and revision annotations express expected stderr, rustfix, feature, or platform behavior. The fixture should remain self-contained and should not depend on broader project state beyond any listed `aux-build` crates.

## Risks
Key risks: moving examples can desynchronize `//~` expectation comments from emitted diagnostics.

## Test/Build Signals
Test/build signals are the Clippy UI annotations and crate attributes. Lints referenced in the file include `manual_map`, `no_effect`, `map_identity`, `unit_arg`, `match_ref_pats`, `redundant_pattern_matching`, `unnecessary_map_on_constructor`, `option_map_unit_fn`, `needless_match`. The harness should compile the fixture, compare emitted diagnostics to `.stderr` expectations where present, and honor directives such as no-rustfix, check-pass, revisions, aux-build, bitwidth ignores, and stderr normalization. A useful local validation target would be the Clippy UI test for this path rather than a standalone binary run.

## Fixture Markers
Crate and harness markers observed near the top of the file:
- `#![warn(clippy::manual_map)]`
- `#![allow(`

Additional source patterns detected:
- `lint expectation comments`
- `allow/expect attributes`
