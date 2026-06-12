# Research: sources/rust-clippy/tests/ui/suspicious_unary_op_formatting.rs

## Purpose
This Rust Clippy UI test exercises unary operator formatting that can be misread. It enables or otherwise targets `clippy::suspicious_unary_op_formatting`, `clippy::needless_ifs` and uses `sources/rust-clippy/tests/ui/suspicious_unary_op_formatting.rs` as a regression fixture for Clippy diagnostics, suggestions, and false-positive boundaries. At 32 line(s), this is a compact regression fixture.

## Important APIs/Data Structures
- Local declarations that shape the fixture: `fn main() {`.
- Lint configuration references: `clippy::suspicious_unary_op_formatting`, `clippy::needless_ifs`.

## Control Flow
- Execution or checking enters through `main`; the UI harness compiles the whole file and validates diagnostics rather than relying on runtime assertions.
- Annotated lines use `//~` expectations near the triggering expressions; there are 4 such marker(s).
- The `main` function groups positive and negative examples so type checking sees realistic expression contexts.

## Dependencies
- The main dependency is the Clippy UI test harness, which interprets `//@` directives and `//~` annotations during compiletest runs.

## Integration Points
- The report target corresponds to the UI fixture path `sources/rust-clippy/tests/ui/suspicious_unary_op_formatting.rs`; expected stderr/rustfix artifacts are normally resolved by Clippy compiletest using the same basename.
- It integrates with the lint implementation(s) for `clippy::suspicious_unary_op_formatting`, `clippy::needless_ifs`, including suggestion applicability where relevant.
- Integration success means the emitted diagnostics continue to match the inline annotations and generated stderr baselines.

## Risks
- The main risk is weakening the fixture by removing the exact syntactic pattern the lint is meant to recognize.

## Test/Build Signals
- The file is expected to produce the annotated Clippy diagnostics under the UI test harness.
- The source contains 4 inline diagnostic expectation marker(s), which are the main oracle for stderr matching.
- Rustfix applicability is expected where the lint normally emits machine-applicable suggestions, unless individual spans are intentionally left unfixable.
- Key top-of-file directives include `#![warn(clippy::suspicious_unary_op_formatting)]`; `#![allow(clippy::needless_ifs)]`.

