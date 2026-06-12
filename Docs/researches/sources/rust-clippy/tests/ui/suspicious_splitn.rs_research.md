# Research: sources/rust-clippy/tests/ui/suspicious_splitn.rs

## Purpose
This Rust Clippy UI test exercises splitn/rsplitn counts that do not affect the requested result. It enables or otherwise targets `clippy::suspicious_splitn`, `clippy::needless_splitn` and uses `sources/rust-clippy/tests/ui/suspicious_splitn.rs` as a regression fixture for Clippy diagnostics, suggestions, and false-positive boundaries. At 37 line(s), this is a compact regression fixture.

## Important APIs/Data Structures
- Frequent method-call surface: `.splitn()` (10), `.rsplitn()` (1), `.splitn_mut()` (1), `.rsplitn_mut()` (1).
- Local declarations that shape the fixture: `fn main() {`.
- Lint configuration references: `clippy::suspicious_splitn`, `clippy::needless_splitn`.

## Control Flow
- Execution or checking enters through `main`; the UI harness compiles the whole file and validates diagnostics rather than relying on runtime assertions.
- The covered control/expression patterns include string split calls (24).
- Annotated lines use `//~` expectations near the triggering expressions; there are 9 such marker(s).
- The `main` function groups positive and negative examples so type checking sees realistic expression contexts.

## Dependencies
- The main dependency is the Clippy UI test harness, which interprets `//@` directives and `//~` annotations during compiletest runs.

## Integration Points
- The report target corresponds to the UI fixture path `sources/rust-clippy/tests/ui/suspicious_splitn.rs`; expected stderr/rustfix artifacts are normally resolved by Clippy compiletest using the same basename.
- It integrates with the lint implementation(s) for `clippy::suspicious_splitn`, `clippy::needless_splitn`, including suggestion applicability where relevant.
- Integration success means the emitted diagnostics continue to match the inline annotations and generated stderr baselines.

## Risks
- The main risk is weakening the fixture by removing the exact syntactic pattern the lint is meant to recognize.

## Test/Build Signals
- The file is expected to produce the annotated Clippy diagnostics under the UI test harness.
- The source contains 9 inline diagnostic expectation marker(s), which are the main oracle for stderr matching.
- Rustfix applicability is expected where the lint normally emits machine-applicable suggestions, unless individual spans are intentionally left unfixable.
- Key top-of-file directives include `#![warn(clippy::suspicious_splitn)]`; `#![allow(clippy::needless_splitn)]`.

