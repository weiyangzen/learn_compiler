# Research: sources/rust-clippy/tests/ui/manual_ignore_case_cmp.rs

## Purpose
This Rust UI fixture validates Clippy `manual_ignore_case_cmp` behavior. It is intentionally shaped as a compact crate that exercises manual lowercase/uppercase comparisons replaceable by eq_ignore_ascii_case. The file contains 182 lines and uses inline UI expectation comments to bind diagnostics to specific source constructs.

## Important APIs/Data Structures
Important source items are the fixture-only APIs and data structures used to trigger or suppress the lint: str, String, char, u8 slices/vectors, OsStr controls, refs, methods, and unsupported Unicode-sensitive cases. These are not reusable library APIs; they are semantic probes for Clippy. The most relevant declarations seen in the file are:
- `fn main() {}`
- `fn variants(a: &str, b: &str) {`
- `fn unsupported(a: char, b: char) {`
- `fn char(a: char, b: char) {`
- `fn u8(a: u8, b: u8) {`
- `fn ref_str(a: &str, b: &str) {`
- `fn ref_ref_str(a: &&str, b: &&str) {`
- `fn string(a: String, b: String) {`
- `fn ref_string(a: String, b: &String) {`
- `fn string_ref_str(a: String, b: &str) {`


## Control Flow
The control flow is fixture-oriented rather than application-oriented. `main` drives many of the expression-level lint cases and keeps otherwise unused examples reachable enough for UI checking; if/else expressions encode both lint-positive idioms and safe counterexamples; macro-expanded code checks whether diagnostics are emitted or suppressed according to span provenance.

## Dependencies
Dependencies and harness directives include:
- `use std::ffi::{OsStr, OsString}`


## Integration Points
The integration point is Clippy's compiletest UI suite under `sources/rust-clippy/tests/ui`. The crate-level lint attributes select the lint under test, while `//~` annotations, `//@` directives, and revision annotations express expected stderr, rustfix, feature, or platform behavior. The fixture should remain self-contained and should not depend on broader project state beyond any listed `aux-build` crates.

## Risks
Key risks: moving examples can desynchronize `//~` expectation comments from emitted diagnostics; macro span handling is part of the contract, so simplifying macro calls can change lint behavior.

## Test/Build Signals
Test/build signals are the Clippy UI annotations and crate attributes. Lints referenced in the file include `manual_ignore_case_cmp`, `deref_addrof`, `op_ref`, `ptr_arg`, `short_circuit_statement`, `unnecessary_operation`. The harness should compile the fixture, compare emitted diagnostics to `.stderr` expectations where present, and honor directives such as no-rustfix, check-pass, revisions, aux-build, bitwidth ignores, and stderr normalization. A useful local validation target would be the Clippy UI test for this path rather than a standalone binary run.

## Fixture Markers
Crate and harness markers observed near the top of the file:
- `#![warn(clippy::manual_ignore_case_cmp)]`
- `#![allow(`

Additional source patterns detected:
- `lint expectation comments`
- `macro expansion coverage`
- `allow/expect attributes`
