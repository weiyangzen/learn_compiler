# Research: sources/rust-clippy/tests/ui/manual_filter_map.rs

## Purpose
This Rust UI fixture validates Clippy `manual_filter_map` behavior. It is intentionally shaped as a compact crate that exercises iterator map/filter combinations manually returning Options. The file contains 192 lines and uses inline UI expectation comments to bind diagnostics to specific source constructs.

## Important APIs/Data Structures
Important source items are the fixture-only APIs and data structures used to trigger or suppress the lint: iterators over vectors and generic iterators, closures, Result controls, references, enum patterns, and suggestion limitations. These are not reusable library APIs; they are semantic probes for Clippy. The most relevant declarations seen in the file are:
- `fn main() {`
- `fn simple_equal() {`
- `fn no_lint() {`
- `fn iter<T>() -> impl Iterator<Item = T> {`
- `fn to_opt<T>(_: T) -> Option<T> {`
- `fn to_res<T>(_: T) -> Result<T, ()> {`
- `fn to_ref<'a, T>(_: T) -> &'a T {`
- `struct Issue8920<'a> {`
- `fn issue_8920() {`
- `fn issue8010() {`


## Control Flow
The control flow is fixture-oriented rather than application-oriented. `main` drives many of the expression-level lint cases and keeps otherwise unused examples reachable enough for UI checking; match expressions provide branch-sensitive examples and negative controls; if/else expressions encode both lint-positive idioms and safe counterexamples.

## Dependencies
Dependencies and harness directives include:
- Only the Rust standard/core prelude and Clippy UI harness behavior are required.


## Integration Points
The integration point is Clippy's compiletest UI suite under `sources/rust-clippy/tests/ui`. The crate-level lint attributes select the lint under test, while `//~` annotations, `//@` directives, and revision annotations express expected stderr, rustfix, feature, or platform behavior. The fixture should remain self-contained and should not depend on broader project state beyond any listed `aux-build` crates.

## Risks
Key risks: moving examples can desynchronize `//~` expectation comments from emitted diagnostics.

## Test/Build Signals
Test/build signals are the Clippy UI annotations and crate attributes. Lints referenced in the file include `manual_filter_map`, `redundant_closure`, `useless_vec`, `struct_field_names`, `unused_unit`. The harness should compile the fixture, compare emitted diagnostics to `.stderr` expectations where present, and honor directives such as no-rustfix, check-pass, revisions, aux-build, bitwidth ignores, and stderr normalization. A useful local validation target would be the Clippy UI test for this path rather than a standalone binary run.

## Fixture Markers
Crate and harness markers observed near the top of the file:
- `#![allow(dead_code)]`
- `#![warn(clippy::manual_filter_map)]`
- `#![allow(clippy::redundant_closure)] // FIXME suggestion may have redundant closure`
- `#![allow(clippy::useless_vec)]`
- `#![allow(clippy::struct_field_names)]`

Additional source patterns detected:
- `lint expectation comments`
- `allow/expect attributes`
