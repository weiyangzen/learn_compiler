# Research: sources/rust-clippy/tests/ui/manual_ilog2.rs

## Purpose
This Rust UI fixture validates Clippy `manual_ilog2` behavior. It is intentionally shaped as a compact crate that exercises manual integer log2 calculations. The file contains 49 lines and uses inline UI expectation comments to bind diagnostics to specific source constructs.

## Important APIs/Data Structures
Important source items are the fixture-only APIs and data structures used to trigger or suppress the lint: leading_zeros/BITS arithmetic, proc macro spans, external macros, and non-integer controls. These are not reusable library APIs; they are semantic probes for Clippy. The most relevant declarations seen in the file are:
- `fn foo(a: u32, b: u64) {`
- `fn wrongly_unmangled_macros() {`
- `struct S {`


## Control Flow
The control flow is fixture-oriented rather than application-oriented. macro-expanded code checks whether diagnostics are emitted or suppressed according to span provenance.

## Dependencies
Dependencies and harness directives include:
- `use proc_macros::{external, with_span}`
- `//@aux-build:proc_macros.rs`


## Integration Points
The integration point is Clippy's compiletest UI suite under `sources/rust-clippy/tests/ui`. The crate-level lint attributes select the lint under test, while `//~` annotations, `//@` directives, and revision annotations express expected stderr, rustfix, feature, or platform behavior. The fixture should remain self-contained and should not depend on broader project state beyond any listed `aux-build` crates.

## Risks
Key risks: moving examples can desynchronize `//~` expectation comments from emitted diagnostics; macro span handling is part of the contract, so simplifying macro calls can change lint behavior.

## Test/Build Signals
Test/build signals are the Clippy UI annotations and crate attributes. Lints referenced in the file include `manual_ilog2`, `unnecessary_operation`. The harness should compile the fixture, compare emitted diagnostics to `.stderr` expectations where present, and honor directives such as no-rustfix, check-pass, revisions, aux-build, bitwidth ignores, and stderr normalization. A useful local validation target would be the Clippy UI test for this path rather than a standalone binary run.

## Fixture Markers
Crate and harness markers observed near the top of the file:
- `//@aux-build:proc_macros.rs`
- `#![warn(clippy::manual_ilog2)]`
- `#![allow(clippy::unnecessary_operation)]`

Additional source patterns detected:
- `lint expectation comments`
- `auxiliary test crates`
- `macro expansion coverage`
- `allow/expect attributes`
