# Research: sources/rust-clippy/tests/ui/manual_next_back.rs

## Purpose
This Rust UI fixture validates Clippy `manual_next_back` behavior. It is intentionally shaped as a compact crate that exercises rev().next() calls replaceable by next_back. The file contains 36 lines and uses inline UI expectation comments to bind diagnostics to specific source constructs.

## Important APIs/Data Structures
Important source items are the fixture-only APIs and data structures used to trigger or suppress the lint: custom DoubleEndedIterator, fake inherent rev/next controls, mutable iterator state, and standard iterator chains. These are not reusable library APIs; they are semantic probes for Clippy. The most relevant declarations seen in the file are:
- `struct FakeIter(std::ops::Range<i32>);`
- `impl FakeIter {`
- `fn rev(self) -> Self {`
- `fn next(&self) {}`
- `impl DoubleEndedIterator for FakeIter {`
- `fn next_back(&mut self) -> Option<Self::Item> {`
- `impl Iterator for FakeIter {`
- `fn next(&mut self) -> Option<Self::Item> {`
- `fn main() {`


## Control Flow
The control flow is fixture-oriented rather than application-oriented. `main` drives many of the expression-level lint cases and keeps otherwise unused examples reachable enough for UI checking; loops are used where iterator or control-flow lints must distinguish manual patterns from valid imperative code.

## Dependencies
Dependencies and harness directives include:
- Only the Rust standard/core prelude and Clippy UI harness behavior are required.


## Integration Points
The integration point is Clippy's compiletest UI suite under `sources/rust-clippy/tests/ui`. The crate-level lint attributes select the lint under test, while `//~` annotations, `//@` directives, and revision annotations express expected stderr, rustfix, feature, or platform behavior. The fixture should remain self-contained and should not depend on broader project state beyond any listed `aux-build` crates.

## Risks
Key risks: moving examples can desynchronize `//~` expectation comments from emitted diagnostics.

## Test/Build Signals
Test/build signals are the Clippy UI annotations and crate attributes. Lints referenced in the file include `manual_next_back`. The harness should compile the fixture, compare emitted diagnostics to `.stderr` expectations where present, and honor directives such as no-rustfix, check-pass, revisions, aux-build, bitwidth ignores, and stderr normalization. A useful local validation target would be the Clippy UI test for this path rather than a standalone binary run.

## Fixture Markers
Crate and harness markers observed near the top of the file:
- `#![allow(unused)]`
- `#![warn(clippy::manual_next_back)]`

Additional source patterns detected:
- `lint expectation comments`
- `allow/expect attributes`
