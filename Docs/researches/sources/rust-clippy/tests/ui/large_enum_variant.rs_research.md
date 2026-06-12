# Research: sources/rust-clippy/tests/ui/large_enum_variant.rs

## Purpose
This Rust UI fixture validates Clippy `large_enum_variant` behavior. It is intentionally shaped as a compact crate that exercises enum layout heuristics for detecting variants whose payloads are much larger than sibling variants. The file contains 264 lines and uses inline UI expectation comments to bind diagnostics to specific source constructs.

## Important APIs/Data Structures
Important source items are the fixture-only APIs and data structures used to trigger or suppress the lint: large and small enum variants, generic payloads, const generic arrays, recursive boxes, Copy implementations, and an issue-specific Bytes/Vec comparison. These are not reusable library APIs; they are semantic probes for Clippy. The most relevant declarations seen in the file are:
- `enum LargeEnum {`
- `enum GenericEnumOk<T> {`
- `enum GenericEnum2<T> {`
- `trait SomeTrait {`
- `enum LargeEnumGeneric<A: SomeTrait> {`
- `enum LargeEnum2 {`
- `enum LargeEnum3 {`
- `enum LargeEnum4 {`
- `enum LargeEnum5 {`
- `enum LargeEnumOk {`


## Control Flow
The control flow is fixture-oriented rather than application-oriented. `main` drives many of the expression-level lint cases and keeps otherwise unused examples reachable enough for UI checking; loops are used where iterator or control-flow lints must distinguish manual patterns from valid imperative code; macro-expanded code checks whether diagnostics are emitted or suppressed according to span provenance.

## Dependencies
Dependencies and harness directives include:
- `use proc_macros::external`
- `use std::sync::atomic::AtomicPtr`
- `//@revisions: r32bit r64bit`
- `//@aux-build:proc_macros.rs`
- `//@no-rustfix`
- `//@[r32bit]ignore-bitwidth: 64`
- `//@[r64bit]ignore-bitwidth: 32`


## Integration Points
The integration point is Clippy's compiletest UI suite under `sources/rust-clippy/tests/ui`. The crate-level lint attributes select the lint under test, while `//~` annotations, `//@` directives, and revision annotations express expected stderr, rustfix, feature, or platform behavior. The fixture should remain self-contained and should not depend on broader project state beyond any listed `aux-build` crates.

## Risks
Key risks: moving examples can desynchronize `//~` expectation comments from emitted diagnostics; rustfix is disabled because suggestions may overlap, be ambiguous, or be intentionally unfixable; diagnostics depend on target pointer width or normalized byte-size output; macro span handling is part of the contract, so simplifying macro calls can change lint behavior.

## Test/Build Signals
Test/build signals are the Clippy UI annotations and crate attributes. Lints referenced in the file include `large_enum_variant`. The harness should compile the fixture, compare emitted diagnostics to `.stderr` expectations where present, and honor directives such as no-rustfix, check-pass, revisions, aux-build, bitwidth ignores, and stderr normalization. A useful local validation target would be the Clippy UI test for this path rather than a standalone binary run.

## Fixture Markers
Crate and harness markers observed near the top of the file:
- `//@revisions: r32bit r64bit`
- `//@aux-build:proc_macros.rs`
- `//@no-rustfix`
- `//@[r32bit]ignore-bitwidth: 64`
- `//@[r64bit]ignore-bitwidth: 32`
- `#![allow(dead_code)]`
- `#![allow(unused_variables)]`
- `#![warn(clippy::large_enum_variant)]`

Additional source patterns detected:
- `lint expectation comments`
- `revision-specific UI testing`
- `auxiliary test crates`
- `macro expansion coverage`
- `rustfix deliberately disabled`
- `allow/expect attributes`
