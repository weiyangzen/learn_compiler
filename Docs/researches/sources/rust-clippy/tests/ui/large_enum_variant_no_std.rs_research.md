# Research: sources/rust-clippy/tests/ui/large_enum_variant_no_std.rs

## Purpose
This Rust UI fixture validates Clippy `large_enum_variant` behavior. It is intentionally shaped as a compact crate that exercises the same enum-size lint in a no_std crate. The file contains 8 lines and uses inline UI expectation comments to bind diagnostics to specific source constructs.

## Important APIs/Data Structures
Important source items are the fixture-only APIs and data structures used to trigger or suppress the lint: a minimal no_std enum with a tiny variant and a large array variant. These are not reusable library APIs; they are semantic probes for Clippy. The most relevant declarations seen in the file are:
- `enum Myenum {`


## Control Flow
The control flow is fixture-oriented rather than application-oriented. It mainly consists of declarations plus small expressions that the UI test harness type-checks.

## Dependencies
Dependencies and harness directives include:
- Only the Rust standard/core prelude and Clippy UI harness behavior are required.


## Integration Points
The integration point is Clippy's compiletest UI suite under `sources/rust-clippy/tests/ui`. The crate-level lint attributes select the lint under test, while `//~` annotations, `//@` directives, and revision annotations express expected stderr, rustfix, feature, or platform behavior. The fixture should remain self-contained and should not depend on broader project state beyond any listed `aux-build` crates.

## Risks
Key risks: moving examples can desynchronize `//~` expectation comments from emitted diagnostics.

## Test/Build Signals
Test/build signals are the Clippy UI annotations and crate attributes. Lints referenced in the file include `large_enum_variant`. The harness should compile the fixture, compare emitted diagnostics to `.stderr` expectations where present, and honor directives such as no-rustfix, check-pass, revisions, aux-build, bitwidth ignores, and stderr normalization. A useful local validation target would be the Clippy UI test for this path rather than a standalone binary run.

## Fixture Markers
Crate and harness markers observed near the top of the file:
- `#![no_std]`
- `#![warn(clippy::large_enum_variant)]`

Additional source patterns detected:
- `lint expectation comments`
