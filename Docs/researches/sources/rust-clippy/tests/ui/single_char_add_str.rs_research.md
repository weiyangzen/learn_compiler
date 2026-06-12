# Research: sources/rust-clippy/tests/ui/single_char_add_str.rs

## Purpose
This Rust Clippy UI test exercises adding one-character string slices where character APIs are clearer. It enables or otherwise targets `clippy::single_char_add_str`, `clippy::needless_raw_strings`, `clippy::needless_raw_string_hashes` and uses `sources/rust-clippy/tests/ui/single_char_add_str.rs` as a regression fixture for Clippy diagnostics, suggestions, and false-positive boundaries. At 76 line(s), this is a focused regression fixture.

## Important APIs/Data Structures
- Relevant library/type surface visible in the fixture: `String`.
- Frequent method-call surface: `.insert_str()` (14), `.push_str()` (11), `.to_string()` (6), `.push()` (1), `.insert()` (1).
- Local declarations that shape the fixture: `macro_rules! get_string {`; `fn main() {`.
- Lint configuration references: `clippy::single_char_add_str`, `clippy::needless_raw_strings`, `clippy::needless_raw_string_hashes`.

## Control Flow
- Execution or checking enters through `main`; the UI harness compiles the whole file and validates diagnostics rather than relying on runtime assertions.
- The covered control/expression patterns include `to_string` calls (6); insert calls (1).
- Annotated lines use `//~` expectations near the triggering expressions; there are 21 such marker(s).
- The `main` function groups positive and negative examples so type checking sees realistic expression contexts.

## Dependencies
- The main dependency is the Clippy UI test harness, which interprets `//@` directives and `//~` annotations during compiletest runs.

## Integration Points
- The report target corresponds to the UI fixture path `sources/rust-clippy/tests/ui/single_char_add_str.rs`; expected stderr/rustfix artifacts are normally resolved by Clippy compiletest using the same basename.
- It integrates with the lint implementation(s) for `clippy::single_char_add_str`, `clippy::needless_raw_strings`, `clippy::needless_raw_string_hashes`, including suggestion applicability where relevant.
- Integration success means the emitted diagnostics continue to match the inline annotations and generated stderr baselines.

## Risks
- Many diagnostic markers make span drift likely when adding or reformatting examples.

## Test/Build Signals
- The file is expected to produce the annotated Clippy diagnostics under the UI test harness.
- The source contains 21 inline diagnostic expectation marker(s), which are the main oracle for stderr matching.
- Rustfix applicability is expected where the lint normally emits machine-applicable suggestions, unless individual spans are intentionally left unfixable.
- Key top-of-file directives include `#![warn(clippy::single_char_add_str)]`; `#![allow(clippy::needless_raw_strings, clippy::needless_raw_string_hashes)]`.

