# Research: sources/rust-clippy/tests/ui/manual_is_ascii_check.rs

## Purpose
This Rust UI fixture validates Clippy `manual_is_ascii_check` behavior. It is intentionally shaped as a compact crate that exercises manual ASCII range checks. The file contains 122 lines and uses inline UI expectation comments to bind diagnostics to specific source constructs.

## Important APIs/Data Structures
Important source items are the fixture-only APIs and data structures used to trigger or suppress the lint: byte/char ranges, refs, generic predicates, take_while, type reference insertion, and MSRV gates for ASCII helpers. These are not reusable library APIs; they are semantic probes for Clippy. The most relevant declarations seen in the file are:
- `fn main() {`
- `fn msrv_1_23() {`
- `fn msrv_1_24() {`
- `fn msrv_1_46() {`
- `fn msrv_1_47() {`
- `fn with_refs() {`
- `fn generics() {`
- `fn a<U>(u: &U) -> bool`
- `fn take_while<Item, F>(cond: F)`
- `fn adds_type_reference() {`


## Control Flow
The control flow is fixture-oriented rather than application-oriented. `main` drives many of the expression-level lint cases and keeps otherwise unused examples reachable enough for UI checking.

## Dependencies
Dependencies and harness directives include:
- Only the Rust standard/core prelude and Clippy UI harness behavior are required.


## Integration Points
The integration point is Clippy's compiletest UI suite under `sources/rust-clippy/tests/ui`. The crate-level lint attributes select the lint under test, while `//~` annotations, `//@` directives, and revision annotations express expected stderr, rustfix, feature, or platform behavior. The fixture should remain self-contained and should not depend on broader project state beyond any listed `aux-build` crates.

## Risks
Key risks: moving examples can desynchronize `//~` expectation comments from emitted diagnostics; MSRV comments mean lint availability and suggestions are version-sensitive.

## Test/Build Signals
Test/build signals are the Clippy UI annotations and crate attributes. Lints referenced in the file include `manual_is_ascii_check`, `msrv`, `deref_addrof`, `needless_borrow`. The harness should compile the fixture, compare emitted diagnostics to `.stderr` expectations where present, and honor directives such as no-rustfix, check-pass, revisions, aux-build, bitwidth ignores, and stderr normalization. A useful local validation target would be the Clippy UI test for this path rather than a standalone binary run.

## Fixture Markers
Crate and harness markers observed near the top of the file:
- `#![allow(unused, dead_code)]`
- `#![warn(clippy::manual_is_ascii_check)]`

Additional source patterns detected:
- `lint expectation comments`
- `MSRV configuration comments`
- `allow/expect attributes`
