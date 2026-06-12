# Research: sources/rust-clippy/tests/ui/manual_let_else.rs

## Purpose
This Rust UI fixture validates Clippy `manual_let_else` behavior. It is intentionally shaped as a compact crate that exercises if-let expressions assigned to locals with diverging else branches. The file contains 591 lines and uses inline UI expectation comments to bind diagnostics to specific source constructs.

## Important APIs/Data Structures
Important source items are the fixture-only APIs and data structures used to trigger or suppress the lint: return/break/continue/panic/abort divergence, tuple bindings, try blocks, uninhabited types, and no-rustfix complex patterns. These are not reusable library APIs; they are semantic probes for Clippy. The most relevant declarations seen in the file are:
- `enum Variant {`
- `fn g() -> Option<()> {`
- `fn main() {}`
- `fn fire() {`
- `fn e() -> Variant {`
- `fn not_fire() {`
- `enum Uninhabited {}`
- `fn un() -> Uninhabited {`
- `fn question_mark() -> Option<()> {`
- `struct S<T> {`


## Control Flow
The control flow is fixture-oriented rather than application-oriented. `main` drives many of the expression-level lint cases and keeps otherwise unused examples reachable enough for UI checking; match expressions provide branch-sensitive examples and negative controls; if/else expressions encode both lint-positive idioms and safe counterexamples; loops are used where iterator or control-flow lints must distinguish manual patterns from valid imperative code; macro-expanded code checks whether diagnostics are emitted or suppressed according to span provenance.

## Dependencies
Dependencies and harness directives include:
- `#![feature(try_blocks)]`
- `//@no-rustfix`


## Integration Points
The integration point is Clippy's compiletest UI suite under `sources/rust-clippy/tests/ui`. The crate-level lint attributes select the lint under test, while `//~` annotations, `//@` directives, and revision annotations express expected stderr, rustfix, feature, or platform behavior. The fixture should remain self-contained and should not depend on broader project state beyond any listed `aux-build` crates.

## Risks
Key risks: moving examples can desynchronize `//~` expectation comments from emitted diagnostics; rustfix is disabled because suggestions may overlap, be ambiguous, or be intentionally unfixable; nightly feature gates make the fixture sensitive to compiler feature stabilization or renaming; macro span handling is part of the contract, so simplifying macro calls can change lint behavior.

## Test/Build Signals
Test/build signals are the Clippy UI annotations and crate attributes. Lints referenced in the file include `collapsible_else_if`, `unused_unit`, `let_unit_value`, `match_single_binding`, `never_loop`, `needless_ifs`, `diverging_sub_expression`, `single_match`, `manual_unwrap_or_default`, `manual_let_else`. The harness should compile the fixture, compare emitted diagnostics to `.stderr` expectations where present, and honor directives such as no-rustfix, check-pass, revisions, aux-build, bitwidth ignores, and stderr normalization. A useful local validation target would be the Clippy UI test for this path rather than a standalone binary run.

## Fixture Markers
Crate and harness markers observed near the top of the file:
- `#![feature(try_blocks)]`
- `#![allow(unused_braces, unused_variables, dead_code)]`
- `#![allow(`
- `#![warn(clippy::manual_let_else)]`
- `//@no-rustfix`

Additional source patterns detected:
- `lint expectation comments`
- `feature gates`
- `macro expansion coverage`
- `rustfix deliberately disabled`
- `allow/expect attributes`
