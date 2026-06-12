# Research: sources/rust-clippy/tests/ui/manual_non_exhaustive_struct.rs

## Purpose
This Rust UI fixture validates Clippy `manual_non_exhaustive` behavior. It is intentionally shaped as a compact crate that exercises manual private unit fields used to simulate non_exhaustive structs. The file contains 86 lines and uses inline UI expectation comments to bind diagnostics to specific source constructs.

## Important APIs/Data Structures
Important source items are the fixture-only APIs and data structures used to trigger or suppress the lint: braced and tuple structs, private/public field mixes, marker shapes, already non_exhaustive cases, and rustfix exclusions. These are not reusable library APIs; they are semantic probes for Clippy. The most relevant declarations seen in the file are:
- `pub struct S {`
- `pub struct Sp {`
- `pub struct PrivateFields {`
- `pub struct NoUnderscore {`
- `pub struct NotUnit {`
- `pub struct OnlyMarker {`
- `pub struct NonExhaustive {`
- `pub struct T(pub i32, pub i32, ());`
- `pub struct Tp(pub i32, pub i32, ());`
- `pub struct PrivateFields(pub i32, i32, ());`


## Control Flow
The control flow is fixture-oriented rather than application-oriented. It mainly consists of declarations plus small expressions that the UI test harness type-checks.

## Dependencies
Dependencies and harness directives include:
- `//@no-rustfix`


## Integration Points
The integration point is Clippy's compiletest UI suite under `sources/rust-clippy/tests/ui`. The crate-level lint attributes select the lint under test, while `//~` annotations, `//@` directives, and revision annotations express expected stderr, rustfix, feature, or platform behavior. The fixture should remain self-contained and should not depend on broader project state beyond any listed `aux-build` crates.

## Risks
Key risks: moving examples can desynchronize `//~` expectation comments from emitted diagnostics; rustfix is disabled because suggestions may overlap, be ambiguous, or be intentionally unfixable.

## Test/Build Signals
Test/build signals are the Clippy UI annotations and crate attributes. Lints referenced in the file include `manual_non_exhaustive`. The harness should compile the fixture, compare emitted diagnostics to `.stderr` expectations where present, and honor directives such as no-rustfix, check-pass, revisions, aux-build, bitwidth ignores, and stderr normalization. A useful local validation target would be the Clippy UI test for this path rather than a standalone binary run.

## Fixture Markers
Crate and harness markers observed near the top of the file:
- `#![warn(clippy::manual_non_exhaustive)]`
- `#![allow(unused)]`
- `//@no-rustfix`

Additional source patterns detected:
- `lint expectation comments`
- `rustfix deliberately disabled`
- `allow/expect attributes`
