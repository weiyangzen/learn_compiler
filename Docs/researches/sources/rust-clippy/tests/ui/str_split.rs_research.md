# Research: sources/rust-clippy/tests/ui/str_split.rs

## Purpose
This Rust Clippy UI test exercises single-character string patterns where char patterns are available. It enables or otherwise targets `clippy::str_split_at_newline`, `clippy::single_char_pattern` and uses `sources/rust-clippy/tests/ui/str_split.rs` as a regression fixture for Clippy diagnostics, suggestions, and false-positive boundaries. At 154 line(s), this is a broad regression fixture.

## Important APIs/Data Structures
- Relevant library/type surface visible in the fixture: `String`.
- Frequent method-call surface: `.split()` (41), `.trim()` (32), `.to_owned()` (1).
- Local declarations that shape the fixture: `struct NotStr<'a> {`; `impl<'a> NotStr<'a> {`; `fn trim(&'a self) -> &'a str {`; `struct DerefsIntoNotStr<'a> {`; `impl<'a> Deref for DerefsIntoNotStr<'a> {`; `type Target = NotStr<'a>;`; `fn deref(&self) -> &Self::Target {`; `struct DerefsIntoStr<'a> {`.
- Lint configuration references: `clippy::str_split_at_newline`, `clippy::single_char_pattern`.

## Control Flow
- Execution or checking enters through `trim`; the UI harness compiles the whole file and validates diagnostics rather than relying on runtime assertions.
- The covered control/expression patterns include `for` loops (2); string split calls (58); trim calls (46); `to_owned` calls (1).
- Annotated lines use `//~` expectations near the triggering expressions; there are 10 such marker(s).
- The `main` function groups positive and negative examples so type checking sees realistic expression contexts.

## Dependencies
- Imports/external crate declarations: `use std::ops::Deref;`
- The main dependency is the Clippy UI test harness, which interprets `//@` directives and `//~` annotations during compiletest runs.

## Integration Points
- The report target corresponds to the UI fixture path `sources/rust-clippy/tests/ui/str_split.rs`; expected stderr/rustfix artifacts are normally resolved by Clippy compiletest using the same basename.
- It integrates with the lint implementation(s) for `clippy::str_split_at_newline`, `clippy::single_char_pattern`, including suggestion applicability where relevant.
- Integration success means the emitted diagnostics continue to match the inline annotations and generated stderr baselines.

## Risks
- The main risk is weakening the fixture by removing the exact syntactic pattern the lint is meant to recognize.

## Test/Build Signals
- The file is expected to produce the annotated Clippy diagnostics under the UI test harness.
- The source contains 10 inline diagnostic expectation marker(s), which are the main oracle for stderr matching.
- Rustfix applicability is expected where the lint normally emits machine-applicable suggestions, unless individual spans are intentionally left unfixable.
- Key top-of-file directives include `#![warn(clippy::str_split_at_newline)]`.

