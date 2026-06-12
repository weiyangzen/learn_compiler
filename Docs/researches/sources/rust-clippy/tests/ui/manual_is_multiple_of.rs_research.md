# Research: sources/rust-clippy/tests/ui/manual_is_multiple_of.rs

## Purpose
This Rust UI fixture validates Clippy `manual_is_multiple_of` behavior. It is intentionally shaped as a compact crate that exercises manual modulo-zero divisibility checks. The file contains 119 lines and uses inline UI expectation comments to bind diagnostics to specific source constructs.

## Important APIs/Data Structures
Important source items are the fixture-only APIs and data structures used to trigger or suppress the lint: a % b == 0 variants, deref suggestions, closures, generic Rem controls, Option helpers, macros, and wrapper types. These are not reusable library APIs; they are semantic probes for Clippy. The most relevant declarations seen in the file are:
- `fn main() {}`
- `fn f(a: u64, b: u64) {`
- `fn g(a: u64, b: u64) {`
- `fn needs_deref(a: &u64, b: &u64) {`
- `fn closures(a: u64, b: u64) {`
- `fn any_rem<T: std::ops::Rem<Output = u32>>(a: T, b: T) {`
- `fn foo() -> Option<u64> {`
- `const fn generate_primes<const N: usize>() -> [u64; N] {`
- `fn bar() -> u32 {`
- `fn wrongly_unmangled_macros(a: u32, b: u32) {`


## Control Flow
The control flow is fixture-oriented rather than application-oriented. `main` drives many of the expression-level lint cases and keeps otherwise unused examples reachable enough for UI checking; if/else expressions encode both lint-positive idioms and safe counterexamples; loops are used where iterator or control-flow lints must distinguish manual patterns from valid imperative code; macro-expanded code checks whether diagnostics are emitted or suppressed according to span provenance.

## Dependencies
Dependencies and harness directives include:
- `//@aux-build: proc_macros.rs`


## Integration Points
The integration point is Clippy's compiletest UI suite under `sources/rust-clippy/tests/ui`. The crate-level lint attributes select the lint under test, while `//~` annotations, `//@` directives, and revision annotations express expected stderr, rustfix, feature, or platform behavior. The fixture should remain self-contained and should not depend on broader project state beyond any listed `aux-build` crates.

## Risks
Key risks: moving examples can desynchronize `//~` expectation comments from emitted diagnostics; MSRV comments mean lint availability and suggestions are version-sensitive; macro span handling is part of the contract, so simplifying macro calls can change lint behavior.

## Test/Build Signals
Test/build signals are the Clippy UI annotations and crate attributes. Lints referenced in the file include `manual_is_multiple_of`, `msrv`. The harness should compile the fixture, compare emitted diagnostics to `.stderr` expectations where present, and honor directives such as no-rustfix, check-pass, revisions, aux-build, bitwidth ignores, and stderr normalization. A useful local validation target would be the Clippy UI test for this path rather than a standalone binary run.

## Fixture Markers
Crate and harness markers observed near the top of the file:
- `//@aux-build: proc_macros.rs`
- `#![warn(clippy::manual_is_multiple_of)]`

Additional source patterns detected:
- `lint expectation comments`
- `MSRV configuration comments`
- `auxiliary test crates`
- `macro expansion coverage`
