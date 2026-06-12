# Research: sources/rust-clippy/tests/ui/manual_is_variant_and.rs

## Purpose
This Rust UI fixture validates Clippy `manual_is_variant_and` behavior. It is intentionally shaped as a compact crate that exercises Option/Result map-or patterns replaceable by is_some_and/is_ok_and/is_err_and. The file contains 270 lines and uses inline UI expectation comments to bind diagnostics to specific source constructs.

## Important APIs/Data Structures
Important source items are the fixture-only APIs and data structures used to trigger or suppress the lint: custom Option-like types, option/result methods, closures, MSRV checks, and auxiliary option helpers. These are not reusable library APIs; they are semantic probes for Clippy. The most relevant declarations seen in the file are:
- `struct Foo<T>(T);`
- `impl<T> Foo<T> {`
- `fn map<F: FnMut(T) -> bool>(self, mut f: F) -> Option<bool> {`
- `fn foo() -> Option<bool> {`
- `fn option_methods() {`
- `fn result_methods() {`
- `fn main() {}`
- `fn issue15202() {`
- `fn iad(b: u8) -> bool {`
- `fn check_option(b: Option<u8>) {`


## Control Flow
The control flow is fixture-oriented rather than application-oriented. `main` drives many of the expression-level lint cases and keeps otherwise unused examples reachable enough for UI checking; loops are used where iterator or control-flow lints must distinguish manual patterns from valid imperative code; macro-expanded code checks whether diagnostics are emitted or suppressed according to span provenance.

## Dependencies
Dependencies and harness directives include:
- `//@aux-build:option_helpers.rs`


## Integration Points
The integration point is Clippy's compiletest UI suite under `sources/rust-clippy/tests/ui`. The crate-level lint attributes select the lint under test, while `//~` annotations, `//@` directives, and revision annotations express expected stderr, rustfix, feature, or platform behavior. The fixture should remain self-contained and should not depend on broader project state beyond any listed `aux-build` crates.

## Risks
Key risks: moving examples can desynchronize `//~` expectation comments from emitted diagnostics; MSRV comments mean lint availability and suggestions are version-sensitive; macro span handling is part of the contract, so simplifying macro calls can change lint behavior.

## Test/Build Signals
Test/build signals are the Clippy UI annotations and crate attributes. Lints referenced in the file include `manual_is_variant_and`, `redundant_closure`, `msrv`. The harness should compile the fixture, compare emitted diagnostics to `.stderr` expectations where present, and honor directives such as no-rustfix, check-pass, revisions, aux-build, bitwidth ignores, and stderr normalization. A useful local validation target would be the Clippy UI test for this path rather than a standalone binary run.

## Fixture Markers
Crate and harness markers observed near the top of the file:
- `//@aux-build:option_helpers.rs`
- `#![warn(clippy::manual_is_variant_and)]`
- `#![allow(clippy::redundant_closure)]`

Additional source patterns detected:
- `lint expectation comments`
- `MSRV configuration comments`
- `auxiliary test crates`
- `macro expansion coverage`
- `allow/expect attributes`
