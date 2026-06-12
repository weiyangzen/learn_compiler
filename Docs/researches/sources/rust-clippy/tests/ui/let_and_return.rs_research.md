# Research: sources/rust-clippy/tests/ui/let_and_return.rs

## Purpose
This Rust UI fixture validates Clippy `let_and_return` behavior. It is intentionally shaped as a compact crate that exercises detecting locals that are immediately returned. The file contains 305 lines and uses inline UI expectation comments to bind diagnostics to specific source constructs.

## Important APIs/Data Structures
Important source items are the fixture-only APIs and data structures used to trigger or suppress the lint: plain lets, borrow and drop-order sensitive cases, edition-specific behavior, closures, traits, macros, and async/block forms. These are not reusable library APIs; they are semantic probes for Clippy. The most relevant declarations seen in the file are:
- `fn test() -> i32 {`
- `fn test_inner() -> i32 {`
- `fn test_nowarn_1() -> i32 {`
- `fn test_nowarn_2() -> i32 {`
- `fn test_nowarn_3() -> (i32, i32) {`
- `fn test_nowarn_4() -> i32 {`
- `fn test_nowarn_5(x: i16) -> u16 {`
- `trait Decode {`
- `fn decode<D: std::io::Read>(d: D) -> Result<Self, ()>`
- `impl<$($x: Decode),*> Decode for ($($x),*) {`


## Control Flow
The control flow is fixture-oriented rather than application-oriented. `main` drives many of the expression-level lint cases and keeps otherwise unused examples reachable enough for UI checking; match expressions provide branch-sensitive examples and negative controls; if/else expressions encode both lint-positive idioms and safe counterexamples; loops are used where iterator or control-flow lints must distinguish manual patterns from valid imperative code; macro-expanded code checks whether diagnostics are emitted or suppressed according to span provenance.

## Dependencies
Dependencies and harness directives include:
- `use std::cell::RefCell`
- `use std::io::{self, BufRead, Stdin}`
- `use std::cell::RefCell`
- `use std::rc::{Rc, Weak}`
- `use std::sync::Arc`
- `//@revisions: edition2021 edition2024`


## Integration Points
The integration point is Clippy's compiletest UI suite under `sources/rust-clippy/tests/ui`. The crate-level lint attributes select the lint under test, while `//~` annotations, `//@` directives, and revision annotations express expected stderr, rustfix, feature, or platform behavior. The fixture should remain self-contained and should not depend on broader project state beyond any listed `aux-build` crates.

## Risks
Key risks: moving examples can desynchronize `//~` expectation comments from emitted diagnostics; macro span handling is part of the contract, so simplifying macro calls can change lint behavior.

## Test/Build Signals
Test/build signals are the Clippy UI annotations and crate attributes. Lints referenced in the file include `let_and_return`, `cast_possible_truncation`, `cast_sign_loss`, `overly_complex_bool_expr`. The harness should compile the fixture, compare emitted diagnostics to `.stderr` expectations where present, and honor directives such as no-rustfix, check-pass, revisions, aux-build, bitwidth ignores, and stderr normalization. A useful local validation target would be the Clippy UI test for this path rather than a standalone binary run.

## Fixture Markers
Crate and harness markers observed near the top of the file:
- `//@revisions: edition2021 edition2024`
- `//@[edition2021] edition:2021`
- `//@[edition2024] edition:2024`
- `#![allow(unused)]`
- `#![warn(clippy::let_and_return)]`

Additional source patterns detected:
- `lint expectation comments`
- `revision-specific UI testing`
- `macro expansion coverage`
- `allow/expect attributes`
