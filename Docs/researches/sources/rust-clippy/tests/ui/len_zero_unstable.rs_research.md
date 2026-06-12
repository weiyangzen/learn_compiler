# Research: sources/rust-clippy/tests/ui/len_zero_unstable.rs

## Purpose
This Rust UI fixture validates Clippy `len_zero` behavior. It is intentionally shaped as a compact crate that exercises unstable ExactSizeIterator::is_empty availability. The file contains 7 lines and uses inline UI expectation comments to bind diagnostics to specific source constructs.

## Important APIs/Data Structures
Important source items are the fixture-only APIs and data structures used to trigger or suppress the lint: a feature-gated dyn ExactSizeIterator check that tests suggestion availability on nightly-only APIs. These are not reusable library APIs; they are semantic probes for Clippy. The most relevant declarations seen in the file are:
- `fn issue15890(vertices: &mut dyn ExactSizeIterator<Item = u8>) -> bool {`


## Control Flow
The control flow is fixture-oriented rather than application-oriented. It mainly consists of declarations plus small expressions that the UI test harness type-checks.

## Dependencies
Dependencies and harness directives include:
- `#![feature(exact_size_is_empty)]`


## Integration Points
The integration point is Clippy's compiletest UI suite under `sources/rust-clippy/tests/ui`. The crate-level lint attributes select the lint under test, while `//~` annotations, `//@` directives, and revision annotations express expected stderr, rustfix, feature, or platform behavior. The fixture should remain self-contained and should not depend on broader project state beyond any listed `aux-build` crates.

## Risks
Key risks: moving examples can desynchronize `//~` expectation comments from emitted diagnostics; nightly feature gates make the fixture sensitive to compiler feature stabilization or renaming.

## Test/Build Signals
Test/build signals are the Clippy UI annotations and crate attributes. Lints referenced in the file include `len_zero`. The harness should compile the fixture, compare emitted diagnostics to `.stderr` expectations where present, and honor directives such as no-rustfix, check-pass, revisions, aux-build, bitwidth ignores, and stderr normalization. A useful local validation target would be the Clippy UI test for this path rather than a standalone binary run.

## Fixture Markers
Crate and harness markers observed near the top of the file:
- `#![warn(clippy::len_zero)]`
- `#![feature(exact_size_is_empty)]`

Additional source patterns detected:
- `lint expectation comments`
- `feature gates`
