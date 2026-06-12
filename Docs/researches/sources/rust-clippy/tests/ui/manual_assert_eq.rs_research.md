# Research: sources/rust-clippy/tests/ui/manual_assert_eq.rs

## Purpose
This Rust UI fixture validates Clippy `manual_assert_eq` behavior. It is intentionally shaped as a compact crate that exercises manual assert equality and inequality patterns. The file contains 114 lines and uses inline UI expectation comments to bind diagnostics to specific source constructs.

## Important APIs/Data Structures
Important source items are the fixture-only APIs and data structures used to trigger or suppress the lint: if + panic comparisons, pointer comparisons, Debug constraints, cross-type PartialEq, proc macro spans, and assert_eq/assert_ne applicability. These are not reusable library APIs; they are semantic probes for Clippy. The most relevant declarations seen in the file are:
- `fn main() {`
- `fn cmp_ptrs(a: *const u8, b: *const u8) {`
- `struct NotDebug;`
- `struct NotDebug2;`
- `impl PartialEq<NotDebug2> for NotDebug {`
- `fn eq(&self, other: &NotDebug2) -> bool {`
- `impl PartialEq<NotDebug> for NotDebug2 {`
- `fn eq(&self, other: &NotDebug) -> bool {`
- `struct IsDebug;`
- `impl PartialEq<IsDebug> for NotDebug {`


## Control Flow
The control flow is fixture-oriented rather than application-oriented. `main` drives many of the expression-level lint cases and keeps otherwise unused examples reachable enough for UI checking; loops are used where iterator or control-flow lints must distinguish manual patterns from valid imperative code; macro-expanded code checks whether diagnostics are emitted or suppressed according to span provenance.

## Dependencies
Dependencies and harness directives include:
- `//@aux-build:proc_macros.rs`


## Integration Points
The integration point is Clippy's compiletest UI suite under `sources/rust-clippy/tests/ui`. The crate-level lint attributes select the lint under test, while `//~` annotations, `//@` directives, and revision annotations express expected stderr, rustfix, feature, or platform behavior. The fixture should remain self-contained and should not depend on broader project state beyond any listed `aux-build` crates.

## Risks
Key risks: moving examples can desynchronize `//~` expectation comments from emitted diagnostics; macro span handling is part of the contract, so simplifying macro calls can change lint behavior.

## Test/Build Signals
Test/build signals are the Clippy UI annotations and crate attributes. Lints referenced in the file include `manual_assert_eq`, `manual_ignore_case_cmp`, `eq_op`, `assertions_on_constants`. The harness should compile the fixture, compare emitted diagnostics to `.stderr` expectations where present, and honor directives such as no-rustfix, check-pass, revisions, aux-build, bitwidth ignores, and stderr normalization. A useful local validation target would be the Clippy UI test for this path rather than a standalone binary run.

## Fixture Markers
Crate and harness markers observed near the top of the file:
- `//@aux-build:proc_macros.rs`
- `#![warn(clippy::manual_assert_eq)]`
- `#![allow(clippy::manual_ignore_case_cmp)] // only raised before the fix`
- `#![expect(clippy::eq_op, clippy::assertions_on_constants)]`

Additional source patterns detected:
- `lint expectation comments`
- `auxiliary test crates`
- `macro expansion coverage`
- `allow/expect attributes`
