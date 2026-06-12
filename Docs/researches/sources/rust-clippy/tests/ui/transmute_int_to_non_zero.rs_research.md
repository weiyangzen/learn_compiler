# Research: sources/rust-clippy/tests/ui/transmute_int_to_non_zero.rs

## Purpose
This Rust Clippy UI test exercises integer-to-NonZero transmutes that bypass validity checks. It enables or otherwise targets `clippy::transmute_int_to_non_zero`, `clippy::missing_transmute_annotations` and uses `sources/rust-clippy/tests/ui/transmute_int_to_non_zero.rs` as a regression fixture for Clippy diagnostics, suggestions, and false-positive boundaries. At 60 line(s), this is a focused regression fixture.

## Important APIs/Data Structures
- Relevant library/type surface visible in the fixture: `NonZero`, `mem::transmute`.
- Local declarations that shape the fixture: `fn main() {`.
- Lint configuration references: `clippy::transmute_int_to_non_zero`, `clippy::missing_transmute_annotations`.

## Control Flow
- Execution or checking enters through `main`; the UI harness compiles the whole file and validates diagnostics rather than relying on runtime assertions.
- The covered control/expression patterns include `unsafe` blocks or functions (20); `std::mem::transmute` (10); transmute operations (22).
- Annotated lines use `//~` expectations near the triggering expressions; there are 10 such marker(s).
- The `main` function groups positive and negative examples so type checking sees realistic expression contexts.

## Dependencies
- Imports/external crate declarations: `use core::num::NonZero;`
- The main dependency is the Clippy UI test harness, which interprets `//@` directives and `//~` annotations during compiletest runs.

## Integration Points
- The report target corresponds to the UI fixture path `sources/rust-clippy/tests/ui/transmute_int_to_non_zero.rs`; expected stderr/rustfix artifacts are normally resolved by Clippy compiletest using the same basename.
- It integrates with the lint implementation(s) for `clippy::transmute_int_to_non_zero`, `clippy::missing_transmute_annotations`, including suggestion applicability where relevant.
- Integration success means the emitted diagnostics continue to match the inline annotations and generated stderr baselines.

## Risks
- Unsafe examples must stay compile-time test inputs only; do not normalize them into runtime-safe code and erase the lint trigger.

## Test/Build Signals
- The file is expected to produce the annotated Clippy diagnostics under the UI test harness.
- The source contains 10 inline diagnostic expectation marker(s), which are the main oracle for stderr matching.
- Rustfix applicability is expected where the lint normally emits machine-applicable suggestions, unless individual spans are intentionally left unfixable.
- Key top-of-file directives include `#![warn(clippy::transmute_int_to_non_zero)]`; `#![allow(clippy::missing_transmute_annotations)]`.

