# Research: sources/rust-clippy/tests/ui/unchecked_time_subtraction.rs

## Purpose
This Rust Clippy UI test exercises time subtraction without checked APIs. It enables or otherwise targets `clippy::unchecked_time_subtraction` and uses `sources/rust-clippy/tests/ui/unchecked_time_subtraction.rs` as a regression fixture for Clippy diagnostics, suggestions, and false-positive boundaries. At 70 line(s), this is a focused regression fixture.

## Important APIs/Data Structures
- Relevant library/type surface visible in the fixture: `Duration`, `Instant`, `Sub`.
- Frequent method-call surface: `.sub()` (2).
- Local declarations that shape the fixture: `fn main() {`; `fn issue16230() {`; `fn issue16234() {`; `macro_rules! duration {`; `fn issue16499() {`.
- Lint configuration references: `clippy::unchecked_time_subtraction`.

## Control Flow
- Execution or checking enters through `main`; the UI harness compiles the whole file and validates diagnostics rather than relying on runtime assertions.
- Annotated lines use `//~` expectations near the triggering expressions; there are 11 such marker(s).
- The `main` function groups positive and negative examples so type checking sees realistic expression contexts.

## Dependencies
- Imports/external crate declarations: `use std::time::{Duration, Instant};` `use std::ops::Sub as _;` `use std::ops::Sub as _;`
- The main dependency is the Clippy UI test harness, which interprets `//@` directives and `//~` annotations during compiletest runs.

## Integration Points
- The report target corresponds to the UI fixture path `sources/rust-clippy/tests/ui/unchecked_time_subtraction.rs`; expected stderr/rustfix artifacts are normally resolved by Clippy compiletest using the same basename.
- It integrates with the lint implementation(s) for `clippy::unchecked_time_subtraction`, including suggestion applicability where relevant.
- Integration success means the emitted diagnostics continue to match the inline annotations and generated stderr baselines.

## Risks
- The main risk is weakening the fixture by removing the exact syntactic pattern the lint is meant to recognize.

## Test/Build Signals
- The file is expected to produce the annotated Clippy diagnostics under the UI test harness.
- The source contains 11 inline diagnostic expectation marker(s), which are the main oracle for stderr matching.
- Rustfix applicability is expected where the lint normally emits machine-applicable suggestions, unless individual spans are intentionally left unfixable.
- Key top-of-file directives include `#![warn(clippy::unchecked_time_subtraction)]`.

