# Research: sources/rust-clippy/tests/ui/len_zero.rs

## Purpose
This Rust UI fixture validates Clippy `len_zero` behavior. It is intentionally shaped as a compact crate that exercises comparisons of len() against zero and their suggested is_empty replacements. The file contains 281 lines and uses inline UI expectation comments to bind diagnostics to specific source constructs.

## Important APIs/Data Structures
Important source items are the fixture-only APIs and data structures used to trigger or suppress the lint: custom len/is_empty APIs, trait methods, Deref, collections, arrays, strings, macros, and comparison direction variants. These are not reusable library APIs; they are semantic probes for Clippy. The most relevant declarations seen in the file are:
- `pub struct One;`
- `struct Wither;`
- `trait TraitsToo {`
- `fn len(&self) -> isize;`
- `impl TraitsToo for One {`
- `fn len(&self) -> isize {`
- `pub struct HasIsEmpty;`
- `impl HasIsEmpty {`
- `pub fn len(&self) -> isize {`
- `fn is_empty(&self) -> bool {`


## Control Flow
The control flow is fixture-oriented rather than application-oriented. `main` drives many of the expression-level lint cases and keeps otherwise unused examples reachable enough for UI checking; if/else expressions encode both lint-positive idioms and safe counterexamples; loops are used where iterator or control-flow lints must distinguish manual patterns from valid imperative code; macro-expanded code checks whether diagnostics are emitted or suppressed according to span provenance.

## Dependencies
Dependencies and harness directives include:
- `use core::ops::Deref`


## Integration Points
The integration point is Clippy's compiletest UI suite under `sources/rust-clippy/tests/ui`. The crate-level lint attributes select the lint under test, while `//~` annotations, `//@` directives, and revision annotations express expected stderr, rustfix, feature, or platform behavior. The fixture should remain self-contained and should not depend on broader project state beyond any listed `aux-build` crates.

## Risks
Key risks: moving examples can desynchronize `//~` expectation comments from emitted diagnostics; macro span handling is part of the contract, so simplifying macro calls can change lint behavior.

## Test/Build Signals
Test/build signals are the Clippy UI annotations and crate attributes. Lints referenced in the file include `len_zero`, `needless_ifs`, `len_without_is_empty`, `const_is_empty`. The harness should compile the fixture, compare emitted diagnostics to `.stderr` expectations where present, and honor directives such as no-rustfix, check-pass, revisions, aux-build, bitwidth ignores, and stderr normalization. A useful local validation target would be the Clippy UI test for this path rather than a standalone binary run.

## Fixture Markers
Crate and harness markers observed near the top of the file:
- `#![warn(clippy::len_zero)]`
- `#![allow(`

Additional source patterns detected:
- `lint expectation comments`
- `auxiliary test crates`
- `macro expansion coverage`
- `allow/expect attributes`
