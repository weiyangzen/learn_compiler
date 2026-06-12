# Research: sources/rust-clippy/tests/ui/manual_pattern_char_comparison.rs

## Purpose
This Rust UI fixture validates Clippy `manual_pattern_char_comparison` behavior. It is intentionally shaped as a compact crate that exercises closures comparing chars against alternatives for string pattern APIs. The file contains 71 lines and uses inline UI expectation comments to bind diagnostics to specific source constructs.

## Important APIs/Data Structures
Important source items are the fixture-only APIs and data structures used to trigger or suppress the lint: find/split-style closures, custom NotStr controls, OR patterns, arrays of chars, and MSRV for pattern arrays. These are not reusable library APIs; they are semantic probes for Clippy. The most relevant declarations seen in the file are:
- `struct NotStr;`
- `impl NotStr {`
- `fn find(&self, _: impl FnMut(char) -> bool) {}`
- `fn main() {`
- `fn msrv_1_57() {`
- `fn msrv_1_58() {`


## Control Flow
The control flow is fixture-oriented rather than application-oriented. `main` drives many of the expression-level lint cases and keeps otherwise unused examples reachable enough for UI checking; match expressions provide branch-sensitive examples and negative controls; if/else expressions encode both lint-positive idioms and safe counterexamples; macro-expanded code checks whether diagnostics are emitted or suppressed according to span provenance.

## Dependencies
Dependencies and harness directives include:
- Only the Rust standard/core prelude and Clippy UI harness behavior are required.


## Integration Points
The integration point is Clippy's compiletest UI suite under `sources/rust-clippy/tests/ui`. The crate-level lint attributes select the lint under test, while `//~` annotations, `//@` directives, and revision annotations express expected stderr, rustfix, feature, or platform behavior. The fixture should remain self-contained and should not depend on broader project state beyond any listed `aux-build` crates.

## Risks
Key risks: moving examples can desynchronize `//~` expectation comments from emitted diagnostics; MSRV comments mean lint availability and suggestions are version-sensitive; macro span handling is part of the contract, so simplifying macro calls can change lint behavior.

## Test/Build Signals
Test/build signals are the Clippy UI annotations and crate attributes. Lints referenced in the file include `manual_pattern_char_comparison`, `msrv`. The harness should compile the fixture, compare emitted diagnostics to `.stderr` expectations where present, and honor directives such as no-rustfix, check-pass, revisions, aux-build, bitwidth ignores, and stderr normalization. A useful local validation target would be the Clippy UI test for this path rather than a standalone binary run.

## Fixture Markers
Crate and harness markers observed near the top of the file:
- `#![warn(clippy::manual_pattern_char_comparison)]`

Additional source patterns detected:
- `lint expectation comments`
- `MSRV configuration comments`
- `macro expansion coverage`
