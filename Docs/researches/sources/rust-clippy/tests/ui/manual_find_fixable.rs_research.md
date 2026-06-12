# Research: sources/rust-clippy/tests/ui/manual_find_fixable.rs

## Purpose
This Rust UI fixture validates Clippy `manual_find` behavior. It is intentionally shaped as a compact crate that exercises fixable manual find loops with varied binding patterns. The file contains 275 lines and uses inline UI expectation comments to bind diagnostics to specific source constructs.

## Important APIs/Data Structures
Important source items are the fixture-only APIs and data structures used to trigger or suppress the lint: HashMap iteration, structs, tuple structs, methods, closures, references, and return style variants. These are not reusable library APIs; they are semantic probes for Clippy. The most relevant declarations seen in the file are:
- `fn lookup(n: u32) -> Option<u32> {`
- `fn with_pat(arr: Vec<(u32, u32)>) -> Option<u32> {`
- `struct Data {`
- `fn with_struct(arr: Vec<Data>) -> Option<Data> {`
- `struct Tuple(usize, usize);`
- `fn with_tuple_struct(arr: Vec<Tuple>) -> Option<usize> {`
- `struct A;`
- `impl A {`
- `fn should_keep(&self) -> bool {`
- `fn with_method_call(arr: Vec<A>) -> Option<A> {`


## Control Flow
The control flow is fixture-oriented rather than application-oriented. `main` drives many of the expression-level lint cases and keeps otherwise unused examples reachable enough for UI checking; if/else expressions encode both lint-positive idioms and safe counterexamples; loops are used where iterator or control-flow lints must distinguish manual patterns from valid imperative code.

## Dependencies
Dependencies and harness directives include:
- `use std::collections::HashMap`


## Integration Points
The integration point is Clippy's compiletest UI suite under `sources/rust-clippy/tests/ui`. The crate-level lint attributes select the lint under test, while `//~` annotations, `//@` directives, and revision annotations express expected stderr, rustfix, feature, or platform behavior. The fixture should remain self-contained and should not depend on broader project state beyond any listed `aux-build` crates.

## Risks
Key risks: moving examples can desynchronize `//~` expectation comments from emitted diagnostics.

## Test/Build Signals
Test/build signals are the Clippy UI annotations and crate attributes. Lints referenced in the file include `manual_find`, `needless_return`, `uninlined_format_args`. The harness should compile the fixture, compare emitted diagnostics to `.stderr` expectations where present, and honor directives such as no-rustfix, check-pass, revisions, aux-build, bitwidth ignores, and stderr normalization. A useful local validation target would be the Clippy UI test for this path rather than a standalone binary run.

## Fixture Markers
Crate and harness markers observed near the top of the file:
- `#![warn(clippy::manual_find)]`
- `#![allow(unused)]`
- `#![allow(clippy::needless_return, clippy::uninlined_format_args)]`

Additional source patterns detected:
- `lint expectation comments`
- `allow/expect attributes`
