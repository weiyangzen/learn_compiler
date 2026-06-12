# Research: sources/rust-clippy/tests/ui/manual_assert.rs

## Purpose
This Rust UI fixture validates Clippy `manual_assert` behavior. It is intentionally shaped as a compact crate that exercises if blocks whose only effect is panic and can be assert!. The file contains 119 lines and uses inline UI expectation comments to bind diagnostics to specific source constructs.

## Important APIs/Data Structures
Important source items are the fixture-only APIs and data structures used to trigger or suppress the lint: edition-specific formatting, constant generics, custom panic messages, doc comments, and nonminimal bool interactions. These are not reusable library APIs; they are semantic probes for Clippy. The most relevant declarations seen in the file are:
- `fn main() {`
- `fn issue7730(a: u8) {`
- `fn issue12505() {`
- `struct Foo<T, const N: usize>(T);`
- `impl<T, const N: usize> Foo<T, N> {`
- `fn issue15227(left: u64, right: u64) -> u64 {`


## Control Flow
The control flow is fixture-oriented rather than application-oriented. `main` drives many of the expression-level lint cases and keeps otherwise unused examples reachable enough for UI checking; if/else expressions encode both lint-positive idioms and safe counterexamples; macro-expanded code checks whether diagnostics are emitted or suppressed according to span provenance.

## Dependencies
Dependencies and harness directives include:
- `//@revisions: edition2018 edition2021`


## Integration Points
The integration point is Clippy's compiletest UI suite under `sources/rust-clippy/tests/ui`. The crate-level lint attributes select the lint under test, while `//~` annotations, `//@` directives, and revision annotations express expected stderr, rustfix, feature, or platform behavior. The fixture should remain self-contained and should not depend on broader project state beyond any listed `aux-build` crates.

## Risks
Key risks: moving examples can desynchronize `//~` expectation comments from emitted diagnostics; macro span handling is part of the contract, so simplifying macro calls can change lint behavior.

## Test/Build Signals
Test/build signals are the Clippy UI annotations and crate attributes. Lints referenced in the file include `manual_assert`, `nonminimal_bool`, `uninlined_format_args`, `useless_vec`. The harness should compile the fixture, compare emitted diagnostics to `.stderr` expectations where present, and honor directives such as no-rustfix, check-pass, revisions, aux-build, bitwidth ignores, and stderr normalization. A useful local validation target would be the Clippy UI test for this path rather than a standalone binary run.

## Fixture Markers
Crate and harness markers observed near the top of the file:
- `//@revisions: edition2018 edition2021`
- `//@[edition2018] edition:2018`
- `//@[edition2021] edition:2021`
- `#![warn(clippy::manual_assert)]`
- `#![allow(dead_code, unused_doc_comments)]`
- `#![allow(clippy::nonminimal_bool, clippy::uninlined_format_args, clippy::useless_vec)]`

Additional source patterns detected:
- `lint expectation comments`
- `revision-specific UI testing`
- `macro expansion coverage`
- `allow/expect attributes`
