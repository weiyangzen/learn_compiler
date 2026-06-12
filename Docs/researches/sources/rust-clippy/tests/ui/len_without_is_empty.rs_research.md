# Research: sources/rust-clippy/tests/ui/len_without_is_empty.rs

## Purpose
This Rust UI fixture validates Clippy `len_without_is_empty` behavior. It is intentionally shaped as a compact crate that exercises public APIs exposing len without a compatible is_empty method. The file contains 488 lines and uses inline UI expectation comments to bind diagnostics to specific source constructs.

## Important APIs/Data Structures
Important source items are the fixture-only APIs and data structures used to trigger or suppress the lint: structs, traits, impl splitting, visibility, receiver mismatches, Option/Result lengths, generics, and trait inheritance. These are not reusable library APIs; they are semantic probes for Clippy. The most relevant declarations seen in the file are:
- `pub struct PubOne;`
- `impl PubOne {`
- `pub fn len(&self) -> isize {`
- `impl PubOne {`
- `pub fn irrelevant(&self) -> bool {`
- `pub struct PubAllowed;`
- `impl PubAllowed {`
- `pub fn len(&self) -> isize {`
- `impl PubAllowed {`
- `pub fn irrelevant(&self) -> bool {`


## Control Flow
The control flow is fixture-oriented rather than application-oriented. `main` drives many of the expression-level lint cases and keeps otherwise unused examples reachable enough for UI checking; async functions or async blocks are included so the lint sees lowered Future/state-machine contexts; if/else expressions encode both lint-positive idioms and safe counterexamples; loops are used where iterator or control-flow lints must distinguish manual patterns from valid imperative code.

## Dependencies
Dependencies and harness directives include:
- Only the Rust standard/core prelude and Clippy UI harness behavior are required.


## Integration Points
The integration point is Clippy's compiletest UI suite under `sources/rust-clippy/tests/ui`. The crate-level lint attributes select the lint under test, while `//~` annotations, `//@` directives, and revision annotations express expected stderr, rustfix, feature, or platform behavior. The fixture should remain self-contained and should not depend on broader project state beyond any listed `aux-build` crates.

## Risks
Key risks: moving examples can desynchronize `//~` expectation comments from emitted diagnostics.

## Test/Build Signals
Test/build signals are the Clippy UI annotations and crate attributes. Lints referenced in the file include `len_without_is_empty`. The harness should compile the fixture, compare emitted diagnostics to `.stderr` expectations where present, and honor directives such as no-rustfix, check-pass, revisions, aux-build, bitwidth ignores, and stderr normalization. A useful local validation target would be the Clippy UI test for this path rather than a standalone binary run.

## Fixture Markers
Crate and harness markers observed near the top of the file:
- `#![warn(clippy::len_without_is_empty)]`
- `#![allow(dead_code, unused)]`

Additional source patterns detected:
- `lint expectation comments`
- `allow/expect attributes`
