# Research: sources/rust-clippy/tests/ui/large_stack_frames.rs

## Purpose
This Rust UI fixture validates Clippy `large_stack_frames` behavior. It is intentionally shaped as a compact crate that exercises stack frame size accounting across generic functions, arrays, returns, arguments, and closures. The file contains 53 lines and uses inline UI expectation comments to bind diagnostics to specific source constructs.

## Important APIs/Data Structures
Important source items are the fixture-only APIs and data structures used to trigger or suppress the lint: large ArrayDefault instances, black_box uses, closure captures, and normalized pointer-width diagnostics. These are not reusable library APIs; they are semantic probes for Clippy. The most relevant declarations seen in the file are:
- `fn generic<T: Default>() {`
- `struct ArrayDefault<const N: usize>([u8; N]);`
- `impl<const N: usize> Default for ArrayDefault<N> {`
- `fn default() -> Self {`
- `fn many_small_arrays() {`
- `fn large_return_value() -> ArrayDefault<1_000_000> {`
- `fn large_fn_arg(x: ArrayDefault<1_000_000>) {`
- `fn has_large_closure() {`
- `fn main() {`


## Control Flow
The control flow is fixture-oriented rather than application-oriented. `main` drives many of the expression-level lint cases and keeps otherwise unused examples reachable enough for UI checking; loops are used where iterator or control-flow lints must distinguish manual patterns from valid imperative code.

## Dependencies
Dependencies and harness directives include:
- `use std::hint::black_box`


## Integration Points
The integration point is Clippy's compiletest UI suite under `sources/rust-clippy/tests/ui`. The crate-level lint attributes select the lint under test, while `//~` annotations, `//@` directives, and revision annotations express expected stderr, rustfix, feature, or platform behavior. The fixture should remain self-contained and should not depend on broader project state beyond any listed `aux-build` crates.

## Risks
Key risks: moving examples can desynchronize `//~` expectation comments from emitted diagnostics; diagnostics depend on target pointer width or normalized byte-size output.

## Test/Build Signals
Test/build signals are the Clippy UI annotations and crate attributes. Lints referenced in the file include `large_stack_frames`. The harness should compile the fixture, compare emitted diagnostics to `.stderr` expectations where present, and honor directives such as no-rustfix, check-pass, revisions, aux-build, bitwidth ignores, and stderr normalization. A useful local validation target would be the Clippy UI test for this path rather than a standalone binary run.

## Fixture Markers
Crate and harness markers observed near the top of the file:
- `//@ normalize-stderr-test: "\b10000(08|16|32)\b" -> "100$$PTR"`
- `//@ normalize-stderr-test: "\b2500(060|120)\b" -> "250$$PTR"`
- `#![allow(unused)]`
- `#![warn(clippy::large_stack_frames)]`

Additional source patterns detected:
- `lint expectation comments`
- `normalization of stderr`
- `allow/expect attributes`
