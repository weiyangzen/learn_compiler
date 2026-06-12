# Research: sources/rust-clippy/tests/ui/starts_ends_with.rs

## Purpose
This Rust Clippy UI test exercises prefix/suffix checks written through slicing or chars. It enables or otherwise targets `clippy::needless_ifs`, `clippy::double_ended_iterator_last`, `clippy::unnecessary_operation` and uses `sources/rust-clippy/tests/ui/starts_ends_with.rs` as a regression fixture for Clippy diagnostics, suggestions, and false-positive boundaries. At 69 line(s), this is a focused regression fixture.

## Important APIs/Data Structures
- Relevant library/type surface visible in the fixture: `String`.
- Frequent method-call surface: `.chars()` (16), `.next()` (6), `.unwrap()` (6), `.last()` (6), `.next_back()` (4), `.ends_with()` (4), `.starts_with()` (2).
- Local declarations that shape the fixture: `fn main() {}`; `fn starts_with() {`; `fn chars_cmp_with_unwrap() {`; `fn ends_with() {`.
- Lint configuration references: `clippy::needless_ifs`, `clippy::double_ended_iterator_last`, `clippy::unnecessary_operation`.

## Control Flow
- Execution or checking enters through `main`; the UI harness compiles the whole file and validates diagnostics rather than relying on runtime assertions.
- The covered control/expression patterns include iterator advancement (6); `chars` iteration (16).
- Annotated lines use `//~` expectations near the triggering expressions; there are 16 such marker(s).
- The `main` function groups positive and negative examples so type checking sees realistic expression contexts.

## Dependencies
- The main dependency is the Clippy UI test harness, which interprets `//@` directives and `//~` annotations during compiletest runs.

## Integration Points
- The report target corresponds to the UI fixture path `sources/rust-clippy/tests/ui/starts_ends_with.rs`; expected stderr/rustfix artifacts are normally resolved by Clippy compiletest using the same basename.
- It integrates with the lint implementation(s) for `clippy::needless_ifs`, `clippy::double_ended_iterator_last`, `clippy::unnecessary_operation`, including suggestion applicability where relevant.
- Integration success means the emitted diagnostics continue to match the inline annotations and generated stderr baselines.

## Risks
- The main risk is weakening the fixture by removing the exact syntactic pattern the lint is meant to recognize.

## Test/Build Signals
- The file is expected to produce the annotated Clippy diagnostics under the UI test harness.
- The source contains 16 inline diagnostic expectation marker(s), which are the main oracle for stderr matching.
- Rustfix applicability is expected where the lint normally emits machine-applicable suggestions, unless individual spans are intentionally left unfixable.
- Key top-of-file directives include `#![allow(clippy::needless_ifs, dead_code, unused_must_use, clippy::double_ended_iterator_last)]`.

