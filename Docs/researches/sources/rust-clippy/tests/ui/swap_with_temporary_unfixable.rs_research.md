# Research: sources/rust-clippy/tests/ui/swap_with_temporary_unfixable.rs

## Purpose
This Rust Clippy UI test exercises manual swaps through temporaries. It enables or otherwise targets `clippy::swap_with_temporary` and uses `sources/rust-clippy/tests/ui/swap_with_temporary_unfixable.rs` as a regression fixture for Clippy diagnostics, suggestions, and false-positive boundaries. At 62 line(s), this is a focused regression fixture.

## Important APIs/Data Structures
- Relevant library/type surface visible in the fixture: `String`.
- Frequent method-call surface: `.last_mut()` (4), `.unwrap()` (4).
- Local declarations that shape the fixture: `fn func() -> String {`; `fn func_returning_refmut(s: &mut String) -> &mut String {`; `fn main() {`; `macro_rules! mac {`; `fn bug(v1: &mut [i32], v2: &mut [i32]) {`.
- Lint configuration references: `clippy::swap_with_temporary`.

## Control Flow
- Execution or checking enters through `func`; the UI harness compiles the whole file and validates diagnostics rather than relying on runtime assertions.
- The covered control/expression patterns include swap-like operations (21).
- Annotated lines use `//~` expectations near the triggering expressions; there are 8 such marker(s).
- The `main` function groups positive and negative examples so type checking sees realistic expression contexts.

## Dependencies
- Imports/external crate declarations: `use std::mem::swap;`
- The main dependency is the Clippy UI test harness, which interprets `//@` directives and `//~` annotations during compiletest runs.

## Integration Points
- The report target corresponds to the UI fixture path `sources/rust-clippy/tests/ui/swap_with_temporary_unfixable.rs`; expected stderr/rustfix artifacts are normally resolved by Clippy compiletest using the same basename.
- It integrates with the lint implementation(s) for `clippy::swap_with_temporary`, including suggestion applicability where relevant.
- Integration success means the emitted diagnostics continue to match the inline annotations and generated stderr baselines.

## Risks
- Changing spans or suggestions may accidentally make an intentionally unfixable case appear rustfixable.

## Test/Build Signals
- The file is expected to produce the annotated Clippy diagnostics under the UI test harness.
- The source contains 8 inline diagnostic expectation marker(s), which are the main oracle for stderr matching.
- It is marked no-rustfix, so suggestions are intentionally absent, ambiguous, or not machine-applicable.
- Key top-of-file directives include `//@no-rustfix`; `#![warn(clippy::swap_with_temporary)]`.

