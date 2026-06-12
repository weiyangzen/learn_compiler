# Research: sources/rust-clippy/tests/ui/legacy_numeric_constants_unfixable.rs

## Purpose
This Rust UI fixture validates Clippy `legacy_numeric_constants` behavior. It is intentionally shaped as a compact crate that exercises unfixable or ambiguous legacy numeric constant uses. The file contains 90 lines and uses inline UI expectation comments to bind diagnostics to specific source constructs.

## Important APIs/Data Structures
Important source items are the fixture-only APIs and data structures used to trigger or suppress the lint: renamed imports, glob imports, raw identifiers, shadowing, macro cases, and MSRV checks. These are not reusable library APIs; they are semantic probes for Clippy. The most relevant declarations seen in the file are:
- `fn main() {`
- `fn ext() {`
- `fn msrv_too_low() {`
- `fn msrv_juust_right() {`
- `fn issue15805() {`


## Control Flow
The control flow is fixture-oriented rather than application-oriented. `main` drives many of the expression-level lint cases and keeps otherwise unused examples reachable enough for UI checking; macro-expanded code checks whether diagnostics are emitted or suppressed according to span provenance.

## Dependencies
Dependencies and harness directives include:
- `use std::u128 as _`
- `use std::u32`
- `use std::u32::MAX`
- `use std::u8::MIN`
- `use std::u32`
- `use std::f32::MIN_POSITIVE`
- `use std::f64`
- `use std::i16::*`
- `use std::u64`
- `use std::u8::MIN`
- `//@no-rustfix`
- `//@aux-build:proc_macros.rs`


## Integration Points
The integration point is Clippy's compiletest UI suite under `sources/rust-clippy/tests/ui`. The crate-level lint attributes select the lint under test, while `//~` annotations, `//@` directives, and revision annotations express expected stderr, rustfix, feature, or platform behavior. The fixture should remain self-contained and should not depend on broader project state beyond any listed `aux-build` crates.

## Risks
Key risks: moving examples can desynchronize `//~` expectation comments from emitted diagnostics; rustfix is disabled because suggestions may overlap, be ambiguous, or be intentionally unfixable; MSRV comments mean lint availability and suggestions are version-sensitive; macro span handling is part of the contract, so simplifying macro calls can change lint behavior.

## Test/Build Signals
Test/build signals are the Clippy UI annotations and crate attributes. Lints referenced in the file include `no_effect`, `legacy_numeric_constants`, `msrv`. The harness should compile the fixture, compare emitted diagnostics to `.stderr` expectations where present, and honor directives such as no-rustfix, check-pass, revisions, aux-build, bitwidth ignores, and stderr normalization. A useful local validation target would be the Clippy UI test for this path rather than a standalone binary run.

## Fixture Markers
Crate and harness markers observed near the top of the file:
- `//@no-rustfix`
- `//@require-annotations-for-level: WARN`
- `//@aux-build:proc_macros.rs`
- `#![allow(clippy::no_effect, deprecated, unused)]`
- `#![warn(clippy::legacy_numeric_constants)]`

Additional source patterns detected:
- `lint expectation comments`
- `MSRV configuration comments`
- `auxiliary test crates`
- `macro expansion coverage`
- `rustfix deliberately disabled`
- `allow/expect attributes`
