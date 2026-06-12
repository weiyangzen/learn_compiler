# Research: sources/rust-clippy/tests/ui/manual_dangling_ptr.rs

## Purpose
This Rust UI fixture validates Clippy `manual_dangling_ptr` behavior. It is intentionally shaped as a compact crate that exercises manual construction of non-null dangling pointers. The file contains 56 lines and uses inline UI expectation comments to bind diagnostics to specific source constructs.

## Important APIs/Data Structures
Important source items are the fixture-only APIs and data structures used to trigger or suppress the lint: raw pointer casts from integer addresses, extern types, ZST/empty cases, mem APIs, and MSRV-gated NonNull::dangling behavior. These are not reusable library APIs; they are semantic probes for Clippy. The most relevant declarations seen in the file are:
- `pub fn foo(_const: *const f32, _mut: *mut i32) {}`
- `fn main() {`
- `fn should_not_lint() {`
- `fn _msrv_1_83() {`
- `fn _msrv_1_84() {`
- `fn issue16459() {`
- `struct Empty;`


## Control Flow
The control flow is fixture-oriented rather than application-oriented. `main` drives many of the expression-level lint cases and keeps otherwise unused examples reachable enough for UI checking.

## Dependencies
Dependencies and harness directives include:
- `use std::mem`
- `#![feature(extern_types)]`


## Integration Points
The integration point is Clippy's compiletest UI suite under `sources/rust-clippy/tests/ui`. The crate-level lint attributes select the lint under test, while `//~` annotations, `//@` directives, and revision annotations express expected stderr, rustfix, feature, or platform behavior. The fixture should remain self-contained and should not depend on broader project state beyond any listed `aux-build` crates.

## Risks
Key risks: moving examples can desynchronize `//~` expectation comments from emitted diagnostics; MSRV comments mean lint availability and suggestions are version-sensitive; nightly feature gates make the fixture sensitive to compiler feature stabilization or renaming.

## Test/Build Signals
Test/build signals are the Clippy UI annotations and crate attributes. Lints referenced in the file include `manual_dangling_ptr`, `msrv`. The harness should compile the fixture, compare emitted diagnostics to `.stderr` expectations where present, and honor directives such as no-rustfix, check-pass, revisions, aux-build, bitwidth ignores, and stderr normalization. A useful local validation target would be the Clippy UI test for this path rather than a standalone binary run.

## Fixture Markers
Crate and harness markers observed near the top of the file:
- `#![feature(extern_types)]`
- `#![warn(clippy::manual_dangling_ptr)]`

Additional source patterns detected:
- `lint expectation comments`
- `MSRV configuration comments`
- `feature gates`
