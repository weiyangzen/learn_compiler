# Research: sources/rust-clippy/tests/ui/string_lit_chars_any.rs

## Purpose
This Rust Clippy UI test exercises checking string literal chars with `any` versus string APIs. It enables or otherwise targets `clippy::eq_op`, `clippy::needless_raw_string_hashes`, `clippy::no_effect`, `clippy::string_lit_chars_any` and uses `sources/rust-clippy/tests/ui/string_lit_chars_any.rs` as a regression fixture for Clippy diagnostics, suggestions, and false-positive boundaries. At 54 line(s), this is a focused regression fixture.

## Important APIs/Data Structures
- Relevant library/type surface visible in the fixture: `String`, `Iterator`.
- Frequent method-call surface: `.chars()` (13), `.any()` (12).
- Local declarations that shape the fixture: `struct NotStringLit;`; `impl NotStringLit {`; `fn chars(&self) -> impl Iterator<Item = char> {`; `fn main() {`.
- Lint configuration references: `clippy::eq_op`, `clippy::needless_raw_string_hashes`, `clippy::no_effect`, `clippy::string_lit_chars_any`.

## Control Flow
- Execution or checking enters through `chars`; the UI harness compiles the whole file and validates diagnostics rather than relying on runtime assertions.
- The covered control/expression patterns include iterator `any` calls (12); `chars` iteration (13).
- Annotated lines use `//~` expectations near the triggering expressions; there are 5 such marker(s).
- The `main` function groups positive and negative examples so type checking sees realistic expression contexts.

## Dependencies
- Imports/external crate declarations: `extern crate proc_macros;`
- Auxiliary UI-test crates: `//@aux-build:proc_macros.rs`.
- The main dependency is the Clippy UI test harness, which interprets `//@` directives and `//~` annotations during compiletest runs.

## Integration Points
- The report target corresponds to the UI fixture path `sources/rust-clippy/tests/ui/string_lit_chars_any.rs`; expected stderr/rustfix artifacts are normally resolved by Clippy compiletest using the same basename.
- It integrates with the lint implementation(s) for `clippy::eq_op`, `clippy::needless_raw_string_hashes`, `clippy::no_effect`, `clippy::string_lit_chars_any`, including suggestion applicability where relevant.
- Integration success means the emitted diagnostics continue to match the inline annotations and generated stderr baselines.

## Risks
- Auxiliary crates/macros affect expansion context, so moving code can alter spans and hygiene.

## Test/Build Signals
- The file is expected to produce the annotated Clippy diagnostics under the UI test harness.
- The source contains 5 inline diagnostic expectation marker(s), which are the main oracle for stderr matching.
- Rustfix applicability is expected where the lint normally emits machine-applicable suggestions, unless individual spans are intentionally left unfixable.
- Key top-of-file directives include `//@aux-build:proc_macros.rs`; `#![allow(clippy::eq_op, clippy::needless_raw_string_hashes, clippy::no_effect, unused)]`; `#![warn(clippy::string_lit_chars_any)]`.

