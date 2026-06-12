# Research: sources/rust-clippy/tests/ui/tests_outside_test_module.rs

## Purpose
This Rust Clippy UI test exercises test functions outside a conventional `tests` module. It enables or otherwise targets `clippy::tests_outside_test_module` and uses `sources/rust-clippy/tests/ui/tests_outside_test_module.rs` as a regression fixture for Clippy diagnostics, suggestions, and false-positive boundaries. At 20 line(s), this is a compact regression fixture.

## Important APIs/Data Structures
- Local declarations that shape the fixture: `fn main() {`; `fn my_test() {}`; `fn my_test() {}`.
- Lint configuration references: `clippy::tests_outside_test_module`.

## Control Flow
- Execution or checking enters through `main`; the UI harness compiles the whole file and validates diagnostics rather than relying on runtime assertions.
- The covered control/expression patterns include test attributes (3).
- Annotated lines use `//~` expectations near the triggering expressions; there are 2 such marker(s).
- The `main` function groups positive and negative examples so type checking sees realistic expression contexts.

## Dependencies
- The main dependency is the Clippy UI test harness, which interprets `//@` directives and `//~` annotations during compiletest runs.

## Integration Points
- The report target corresponds to the UI fixture path `sources/rust-clippy/tests/ui/tests_outside_test_module.rs`; expected stderr/rustfix artifacts are normally resolved by Clippy compiletest using the same basename.
- It integrates with the lint implementation(s) for `clippy::tests_outside_test_module`, including suggestion applicability where relevant.
- Harness directives include //@require-annotations-for-level: WARN.
- Integration success means the emitted diagnostics continue to match the inline annotations and generated stderr baselines.

## Risks
- The main risk is weakening the fixture by removing the exact syntactic pattern the lint is meant to recognize.

## Test/Build Signals
- The file is expected to produce the annotated Clippy diagnostics under the UI test harness.
- The source contains 2 inline diagnostic expectation marker(s), which are the main oracle for stderr matching.
- Rustfix applicability is expected where the lint normally emits machine-applicable suggestions, unless individual spans are intentionally left unfixable.
- Harness configuration signals: //@require-annotations-for-level: WARN.
- Key top-of-file directives include `//@require-annotations-for-level: WARN`; `#![allow(unused)]`; `#![warn(clippy::tests_outside_test_module)]`.

