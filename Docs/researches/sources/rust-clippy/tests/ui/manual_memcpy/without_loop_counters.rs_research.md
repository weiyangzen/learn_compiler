# Research: sources/rust-clippy/tests/ui/manual_memcpy/without_loop_counters.rs

## Purpose
This Rust UI fixture validates Clippy `manual_memcpy` behavior. It is intentionally shaped as a compact crate that exercises manual slice copying without independent loop-counter semantics. The file contains 247 lines and uses inline UI expectation comments to bind diagnostics to specific source constructs.

## Important APIs/Data Structures
Important source items are the fixture-only APIs and data structures used to trigger or suppress the lint: copy and clone loops, custom Index impls, strings, slices, overlapping destinations, and no-op controls. These are not reusable library APIs; they are semantic probes for Clippy. The most relevant declarations seen in the file are:
- `pub fn manual_copy(src: &[i32], dst: &mut [i32], dst2: &mut [i32]) {`
- `struct DummyStruct(i32);`
- `impl ::std::ops::Index<usize> for DummyStruct {`
- `fn index(&self, _: usize) -> &i32 {`
- `pub fn manual_clone(src: &[String], dst: &mut [String]) {`
- `fn main() {}`


## Control Flow
The control flow is fixture-oriented rather than application-oriented. `main` drives many of the expression-level lint cases and keeps otherwise unused examples reachable enough for UI checking; if/else expressions encode both lint-positive idioms and safe counterexamples; loops are used where iterator or control-flow lints must distinguish manual patterns from valid imperative code.

## Dependencies
Dependencies and harness directives include:
- Only the Rust standard/core prelude and Clippy UI harness behavior are required.


## Integration Points
The integration point is Clippy's compiletest UI suite under `sources/rust-clippy/tests/ui`. The crate-level lint attributes select the lint under test, while `//~` annotations, `//@` directives, and revision annotations express expected stderr, rustfix, feature, or platform behavior. The fixture should remain self-contained and should not depend on broader project state beyond any listed `aux-build` crates.

## Risks
Key risks: moving examples can desynchronize `//~` expectation comments from emitted diagnostics.

## Test/Build Signals
Test/build signals are the Clippy UI annotations and crate attributes. Lints referenced in the file include `manual_memcpy`, `assigning_clones`, `useless_vec`, `needless_range_loop`, `manual_slice_fill`, `redundant_slicing`, `identity_op`, `reversed_empty_ranges`. The harness should compile the fixture, compare emitted diagnostics to `.stderr` expectations where present, and honor directives such as no-rustfix, check-pass, revisions, aux-build, bitwidth ignores, and stderr normalization. A useful local validation target would be the Clippy UI test for this path rather than a standalone binary run.

## Fixture Markers
Crate and harness markers observed near the top of the file:
- `#![warn(clippy::manual_memcpy)]`
- `#![allow(`

Additional source patterns detected:
- `lint expectation comments`
- `allow/expect attributes`
