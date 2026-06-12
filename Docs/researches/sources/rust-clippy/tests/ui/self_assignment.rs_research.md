# Research: sources/rust-clippy/tests/ui/self_assignment.rs

## Purpose
This Rust Clippy UI test exercises assignments where the left and right sides name the same storage. It enables or otherwise targets `clippy::self_assignment`, `clippy::useless_vec`, `clippy::needless_pass_by_ref_mut`, `clippy::mixed_read_write_in_expression` and uses `sources/rust-clippy/tests/ui/self_assignment.rs` as a regression fixture for Clippy diagnostics, suggestions, and false-positive boundaries. At 88 line(s), this is a focused regression fixture.

## Important APIs/Data Structures
- Relevant library/type surface visible in the fixture: `Vec`.
- Local declarations that shape the fixture: `pub struct S<'a> {`; `pub fn positives(mut a: usize, b: &mut u32, mut s: S) {`; `pub fn negatives_not_equal(mut a: usize, b: &mut usize, mut s: S) {`; `pub fn negatives_side_effects() {`; `fn next(n: &mut usize) -> usize {`; `fn main() {}`.
- Lint configuration references: `clippy::self_assignment`, `clippy::useless_vec`, `clippy::needless_pass_by_ref_mut`, `clippy::mixed_read_write_in_expression`.

## Control Flow
- Execution or checking enters through `positives`; the UI harness compiles the whole file and validates diagnostics rather than relying on runtime assertions.
- Annotated lines use `//~` expectations near the triggering expressions; there are 11 such marker(s).
- The `main` function groups positive and negative examples so type checking sees realistic expression contexts.

## Dependencies
- The main dependency is the Clippy UI test harness, which interprets `//@` directives and `//~` annotations during compiletest runs.

## Integration Points
- The report target corresponds to the UI fixture path `sources/rust-clippy/tests/ui/self_assignment.rs`; expected stderr/rustfix artifacts are normally resolved by Clippy compiletest using the same basename.
- It integrates with the lint implementation(s) for `clippy::self_assignment`, `clippy::useless_vec`, `clippy::needless_pass_by_ref_mut`, `clippy::mixed_read_write_in_expression`, including suggestion applicability where relevant.
- Integration success means the emitted diagnostics continue to match the inline annotations and generated stderr baselines.

## Risks
- The main risk is weakening the fixture by removing the exact syntactic pattern the lint is meant to recognize.

## Test/Build Signals
- The file is expected to produce the annotated Clippy diagnostics under the UI test harness.
- The source contains 11 inline diagnostic expectation marker(s), which are the main oracle for stderr matching.
- Rustfix applicability is expected where the lint normally emits machine-applicable suggestions, unless individual spans are intentionally left unfixable.
- Key top-of-file directives include `#![warn(clippy::self_assignment)]`; `#![allow(clippy::useless_vec, clippy::needless_pass_by_ref_mut)]`.

