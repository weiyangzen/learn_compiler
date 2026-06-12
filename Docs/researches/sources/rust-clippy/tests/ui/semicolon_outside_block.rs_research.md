# Research: sources/rust-clippy/tests/ui/semicolon_outside_block.rs

## Purpose
This Rust Clippy UI test exercises outer semicolon placement after block expressions. It enables or otherwise targets `clippy::unused_unit`, `clippy::unnecessary_operation`, `clippy::no_effect`, `clippy::single_element_loop`, `clippy::semicolon_outside_block` and uses `sources/rust-clippy/tests/ui/semicolon_outside_block.rs` as a regression fixture for Clippy diagnostics, suggestions, and false-positive boundaries. At 123 line(s), this is a focused regression fixture.

## Important APIs/Data Structures
- Local declarations that shape the fixture: `macro_rules! m {`; `fn unit_fn_block() {`; `fn main() {`; `fn issue14926() {`; `macro_rules! gen_code {`.
- Lint configuration references: `clippy::unused_unit`, `clippy::unnecessary_operation`, `clippy::no_effect`, `clippy::single_element_loop`, `clippy::semicolon_outside_block`.

## Control Flow
- Execution or checking enters through `unit_fn_block`; the UI harness compiles the whole file and validates diagnostics rather than relying on runtime assertions.
- The covered control/expression patterns include `for` loops (2); `loop` blocks (2); `unsafe` blocks or functions (5).
- Annotated lines use `//~` expectations near the triggering expressions; there are 6 such marker(s).
- The `main` function groups positive and negative examples so type checking sees realistic expression contexts.

## Dependencies
- The main dependency is the Clippy UI test harness, which interprets `//@` directives and `//~` annotations during compiletest runs.

## Integration Points
- The report target corresponds to the UI fixture path `sources/rust-clippy/tests/ui/semicolon_outside_block.rs`; expected stderr/rustfix artifacts are normally resolved by Clippy compiletest using the same basename.
- It integrates with the lint implementation(s) for `clippy::unused_unit`, `clippy::unnecessary_operation`, `clippy::no_effect`, `clippy::single_element_loop`, `clippy::semicolon_outside_block`, including suggestion applicability where relevant.
- Integration success means the emitted diagnostics continue to match the inline annotations and generated stderr baselines.

## Risks
- Unsafe examples must stay compile-time test inputs only; do not normalize them into runtime-safe code and erase the lint trigger.

## Test/Build Signals
- The file is expected to produce the annotated Clippy diagnostics under the UI test harness.
- The source contains 6 inline diagnostic expectation marker(s), which are the main oracle for stderr matching.
- Rustfix applicability is expected where the lint normally emits machine-applicable suggestions, unless individual spans are intentionally left unfixable.
- Key top-of-file directives include `#![allow(`; `#![warn(clippy::semicolon_outside_block)]`.

