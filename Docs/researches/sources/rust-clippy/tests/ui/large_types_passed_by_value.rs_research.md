# Research: sources/rust-clippy/tests/ui/large_types_passed_by_value.rs

## Purpose
This Rust UI fixture validates Clippy `large_types_passed_by_value` behavior. It is intentionally shaped as a compact crate that exercises by-value argument linting for large Copy types. The file contains 74 lines and uses inline UI expectation comments to bind diagnostics to specific source constructs.

## Important APIs/Data Structures
Important source items are the fixture-only APIs and data structures used to trigger or suppress the lint: large Copy/non-Copy structs, by-reference controls, public function boundaries, mut parameters, and method receivers. These are not reusable library APIs; they are semantic probes for Clippy. The most relevant declarations seen in the file are:
- `pub struct Large([u8; 2048]);`
- `pub struct LargeAndCopy([u8; 2048]);`
- `pub struct Small([u8; 4]);`
- `pub struct SmallAndCopy([u8; 4]);`
- `fn small(a: Small, b: SmallAndCopy) {}`
- `fn not_copy(a: Large) {}`
- `fn by_ref(a: &Large, b: &LargeAndCopy) {}`
- `fn mutable(mut a: LargeAndCopy) {}`
- `fn bad(a: LargeAndCopy) {}`
- `pub fn bad_but_pub(a: LargeAndCopy) {}`


## Control Flow
The control flow is fixture-oriented rather than application-oriented. `main` drives many of the expression-level lint cases and keeps otherwise unused examples reachable enough for UI checking; loops are used where iterator or control-flow lints must distinguish manual patterns from valid imperative code.

## Dependencies
Dependencies and harness directives include:
- `//@no-rustfix`


## Integration Points
The integration point is Clippy's compiletest UI suite under `sources/rust-clippy/tests/ui`. The crate-level lint attributes select the lint under test, while `//~` annotations, `//@` directives, and revision annotations express expected stderr, rustfix, feature, or platform behavior. The fixture should remain self-contained and should not depend on broader project state beyond any listed `aux-build` crates.

## Risks
Key risks: moving examples can desynchronize `//~` expectation comments from emitted diagnostics; rustfix is disabled because suggestions may overlap, be ambiguous, or be intentionally unfixable; diagnostics depend on target pointer width or normalized byte-size output.

## Test/Build Signals
Test/build signals are the Clippy UI annotations and crate attributes. Lints referenced in the file include `large_types_passed_by_value`. The harness should compile the fixture, compare emitted diagnostics to `.stderr` expectations where present, and honor directives such as no-rustfix, check-pass, revisions, aux-build, bitwidth ignores, and stderr normalization. A useful local validation target would be the Clippy UI test for this path rather than a standalone binary run.

## Fixture Markers
Crate and harness markers observed near the top of the file:
- `//@normalize-stderr-test: "\(\d+ byte\)" -> "(N byte)"`
- `//@normalize-stderr-test: "\(limit: \d+ byte\)" -> "(limit: N byte)"`
- `//@no-rustfix`
- `#![warn(clippy::large_types_passed_by_value)]`

Additional source patterns detected:
- `lint expectation comments`
- `rustfix deliberately disabled`
- `normalization of stderr`
