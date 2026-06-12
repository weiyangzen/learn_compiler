# Research: sources/rust-clippy/tests/ui/manual_pop_if_unfixable.rs

## Purpose
This Rust UI fixture validates Clippy `manual_pop_if` behavior. It is intentionally shaped as a compact crate that exercises unfixable conditional pop patterns. The file contains 128 lines and uses inline UI expectation comments to bind diagnostics to specific source constructs.

## Important APIs/Data Structures
Important source items are the fixture-only APIs and data structures used to trigger or suppress the lint: Vec last/pop sequences using shapes that trigger the lint but cannot receive reliable rustfix suggestions. These are not reusable library APIs; they are semantic probes for Clippy. The most relevant declarations seen in the file are:
- `fn main() {}`
- `fn is_some_and_pattern(mut vec: Vec<i32>) {`
- `fn if_let_pattern(mut vec: Vec<i32>) {`
- `fn let_chain_pattern(mut vec: Vec<i32>) {`
- `fn map_unwrap_or_pattern(mut vec: Vec<i32>) {`


## Control Flow
The control flow is fixture-oriented rather than application-oriented. `main` drives many of the expression-level lint cases and keeps otherwise unused examples reachable enough for UI checking; if/else expressions encode both lint-positive idioms and safe counterexamples.

## Dependencies
Dependencies and harness directives include:
- `//@no-rustfix`


## Integration Points
The integration point is Clippy's compiletest UI suite under `sources/rust-clippy/tests/ui`. The crate-level lint attributes select the lint under test, while `//~` annotations, `//@` directives, and revision annotations express expected stderr, rustfix, feature, or platform behavior. The fixture should remain self-contained and should not depend on broader project state beyond any listed `aux-build` crates.

## Risks
Key risks: moving examples can desynchronize `//~` expectation comments from emitted diagnostics; rustfix is disabled because suggestions may overlap, be ambiguous, or be intentionally unfixable.

## Test/Build Signals
Test/build signals are the Clippy UI annotations and crate attributes. Lints referenced in the file include `manual_pop_if`, `collapsible_if`, `redundant_closure`. The harness should compile the fixture, compare emitted diagnostics to `.stderr` expectations where present, and honor directives such as no-rustfix, check-pass, revisions, aux-build, bitwidth ignores, and stderr normalization. A useful local validation target would be the Clippy UI test for this path rather than a standalone binary run.

## Fixture Markers
Crate and harness markers observed near the top of the file:
- `#![warn(clippy::manual_pop_if)]`
- `#![allow(clippy::collapsible_if, clippy::redundant_closure)]`
- `//@no-rustfix`

Additional source patterns detected:
- `lint expectation comments`
- `rustfix deliberately disabled`
- `allow/expect attributes`
