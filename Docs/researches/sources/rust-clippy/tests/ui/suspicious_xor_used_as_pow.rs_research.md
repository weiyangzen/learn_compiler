# Research: sources/rust-clippy/tests/ui/suspicious_xor_used_as_pow.rs

## Purpose
This Rust Clippy UI test exercises uses of `^` that look like exponentiation. It enables or otherwise targets `clippy::suspicious_xor_used_as_pow`, `clippy::eq_op` and uses `sources/rust-clippy/tests/ui/suspicious_xor_used_as_pow.rs` as a regression fixture for Clippy diagnostics, suggestions, and false-positive boundaries. At 48 line(s), this is a compact regression fixture.

## Important APIs/Data Structures
- Local declarations that shape the fixture: `macro_rules! macro_test {`; `macro_rules! macro_test_inside {`; `fn main() {`.
- Lint configuration references: `clippy::suspicious_xor_used_as_pow`, `clippy::eq_op`.

## Control Flow
- Execution or checking enters through `main`; the UI harness compiles the whole file and validates diagnostics rather than relying on runtime assertions.
- Annotated lines use `//~` expectations near the triggering expressions; there are 7 such marker(s).
- The `main` function groups positive and negative examples so type checking sees realistic expression contexts.

## Dependencies
- The main dependency is the Clippy UI test harness, which interprets `//@` directives and `//~` annotations during compiletest runs.

## Integration Points
- The report target corresponds to the UI fixture path `sources/rust-clippy/tests/ui/suspicious_xor_used_as_pow.rs`; expected stderr/rustfix artifacts are normally resolved by Clippy compiletest using the same basename.
- It integrates with the lint implementation(s) for `clippy::suspicious_xor_used_as_pow`, `clippy::eq_op`, including suggestion applicability where relevant.
- Integration success means the emitted diagnostics continue to match the inline annotations and generated stderr baselines.

## Risks
- Changing spans or suggestions may accidentally make an intentionally unfixable case appear rustfixable.

## Test/Build Signals
- The file is expected to produce the annotated Clippy diagnostics under the UI test harness.
- The source contains 7 inline diagnostic expectation marker(s), which are the main oracle for stderr matching.
- It is marked no-rustfix, so suggestions are intentionally absent, ambiguous, or not machine-applicable.
- Key top-of-file directives include `#![allow(unused)]`; `#![warn(clippy::suspicious_xor_used_as_pow)]`; `#![allow(clippy::eq_op)]`; `//@no-rustfix`.

