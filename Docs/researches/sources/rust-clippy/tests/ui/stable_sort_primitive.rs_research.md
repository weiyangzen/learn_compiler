# Research: sources/rust-clippy/tests/ui/stable_sort_primitive.rs

## Purpose
This Rust Clippy UI test exercises stable sorting of primitive values where unstable sort is sufficient. It enables or otherwise targets `clippy::stable_sort_primitive`, `clippy::useless_vec` and uses `sources/rust-clippy/tests/ui/stable_sort_primitive.rs` as a regression fixture for Clippy diagnostics, suggestions, and false-positive boundaries. At 39 line(s), this is a compact regression fixture.

## Important APIs/Data Structures
- Relevant library/type surface visible in the fixture: `String`.
- Frequent method-call surface: `.sort()` (10), `.sort_by_key()` (2), `.sort_by()` (1), `.cmp()` (1).
- Local declarations that shape the fixture: `fn main() {`.
- Lint configuration references: `clippy::stable_sort_primitive`, `clippy::useless_vec`.

## Control Flow
- Execution or checking enters through `main`; the UI harness compiles the whole file and validates diagnostics rather than relying on runtime assertions.
- Annotated lines use `//~` expectations near the triggering expressions; there are 7 such marker(s).
- The `main` function groups positive and negative examples so type checking sees realistic expression contexts.

## Dependencies
- The main dependency is the Clippy UI test harness, which interprets `//@` directives and `//~` annotations during compiletest runs.

## Integration Points
- The report target corresponds to the UI fixture path `sources/rust-clippy/tests/ui/stable_sort_primitive.rs`; expected stderr/rustfix artifacts are normally resolved by Clippy compiletest using the same basename.
- It integrates with the lint implementation(s) for `clippy::stable_sort_primitive`, `clippy::useless_vec`, including suggestion applicability where relevant.
- Integration success means the emitted diagnostics continue to match the inline annotations and generated stderr baselines.

## Risks
- The main risk is weakening the fixture by removing the exact syntactic pattern the lint is meant to recognize.

## Test/Build Signals
- The file is expected to produce the annotated Clippy diagnostics under the UI test harness.
- The source contains 7 inline diagnostic expectation marker(s), which are the main oracle for stderr matching.
- Rustfix applicability is expected where the lint normally emits machine-applicable suggestions, unless individual spans are intentionally left unfixable.
- Key top-of-file directives include `#![warn(clippy::stable_sort_primitive)]`; `#![allow(clippy::useless_vec)]`.

