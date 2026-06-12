# Research: sources/rust-clippy/tests/ui/manual_c_str_literals.rs

## Purpose
This Rust UI fixture validates Clippy `manual_c_str_literals` behavior. It is intentionally shaped as a compact crate that exercises manual CStr construction from nul-terminated byte strings. The file contains 77 lines and uses inline UI expectation comments to bind diagnostics to specific source constructs.

## Important APIs/Data Structures
Important source items are the fixture-only APIs and data structures used to trigger or suppress the lint: edition/MSRV behavior before and after C string literal stabilization and std::ffi::CStr APIs. These are not reusable library APIs; they are semantic probes for Clippy. The most relevant declarations seen in the file are:
- `fn pre_stabilization() {`
- `fn post_stabilization() {`
- `fn main() {`


## Control Flow
The control flow is fixture-oriented rather than application-oriented. `main` drives many of the expression-level lint cases and keeps otherwise unused examples reachable enough for UI checking; macro-expanded code checks whether diagnostics are emitted or suppressed according to span provenance.

## Dependencies
Dependencies and harness directives include:
- `use std::ffi::CStr`
- `//@revisions: edition2018 edition2021`
- `//@[edition2018] check-pass`


## Integration Points
The integration point is Clippy's compiletest UI suite under `sources/rust-clippy/tests/ui`. The crate-level lint attributes select the lint under test, while `//~` annotations, `//@` directives, and revision annotations express expected stderr, rustfix, feature, or platform behavior. The fixture should remain self-contained and should not depend on broader project state beyond any listed `aux-build` crates.

## Risks
Key risks: moving examples can desynchronize `//~` expectation comments from emitted diagnostics; MSRV comments mean lint availability and suggestions are version-sensitive; macro span handling is part of the contract, so simplifying macro calls can change lint behavior.

## Test/Build Signals
Test/build signals are the Clippy UI annotations and crate attributes. Lints referenced in the file include `manual_c_str_literals`, `no_effect`, `msrv`. The harness should compile the fixture, compare emitted diagnostics to `.stderr` expectations where present, and honor directives such as no-rustfix, check-pass, revisions, aux-build, bitwidth ignores, and stderr normalization. A useful local validation target would be the Clippy UI test for this path rather than a standalone binary run.

## Fixture Markers
Crate and harness markers observed near the top of the file:
- `//@revisions: edition2018 edition2021`
- `//@[edition2018] edition:2018`
- `//@[edition2021] edition:2021`
- `//@[edition2018] check-pass`
- `#![warn(clippy::manual_c_str_literals)]`
- `#![allow(clippy::no_effect)]`

Additional source patterns detected:
- `lint expectation comments`
- `MSRV configuration comments`
- `revision-specific UI testing`
- `macro expansion coverage`
- `allow/expect attributes`
