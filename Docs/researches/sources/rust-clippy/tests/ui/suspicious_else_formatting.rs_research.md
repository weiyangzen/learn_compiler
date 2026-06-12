# Research: sources/rust-clippy/tests/ui/suspicious_else_formatting.rs

## Purpose
This Rust Clippy UI test exercises `else` formatting that may hide a missing `else` branch. It enables or otherwise targets `clippy::suspicious_else_formatting`, `clippy::possible_missing_else`, `clippy::if_same_then_else`, `clippy::let_unit_value`, `clippy::needless_ifs`, `clippy::needless_else` and uses `sources/rust-clippy/tests/ui/suspicious_else_formatting.rs` as a regression fixture for Clippy diagnostics, suggestions, and false-positive boundaries. At 163 line(s), this is a broad regression fixture.

## Important APIs/Data Structures
- Local declarations that shape the fixture: `fn foo() -> bool {`; `fn main() {`; `struct _Foo(u32, u32);`.
- Lint configuration references: `clippy::suspicious_else_formatting`, `clippy::possible_missing_else`, `clippy::if_same_then_else`, `clippy::let_unit_value`, `clippy::needless_ifs`, `clippy::needless_else`.

## Control Flow
- Execution or checking enters through `foo`; the UI harness compiles the whole file and validates diagnostics rather than relying on runtime assertions.
- The covered control/expression patterns include `for` loops (1).
- Annotated lines use `//~` expectations near the triggering expressions; there are 9 such marker(s).
- The `main` function groups positive and negative examples so type checking sees realistic expression contexts.

## Dependencies
- Imports/external crate declarations: `extern crate proc_macro_suspicious_else_formatting;` `use proc_macro_suspicious_else_formatting::DeriveBadSpan;`
- Auxiliary UI-test crates: `//@aux-build:proc_macro_suspicious_else_formatting.rs`.
- The main dependency is the Clippy UI test harness, which interprets `//@` directives and `//~` annotations during compiletest runs.

## Integration Points
- The report target corresponds to the UI fixture path `sources/rust-clippy/tests/ui/suspicious_else_formatting.rs`; expected stderr/rustfix artifacts are normally resolved by Clippy compiletest using the same basename.
- It integrates with the lint implementation(s) for `clippy::suspicious_else_formatting`, `clippy::possible_missing_else`, `clippy::if_same_then_else`, `clippy::let_unit_value`, `clippy::needless_ifs`, `clippy::needless_else`, including suggestion applicability where relevant.
- Integration success means the emitted diagnostics continue to match the inline annotations and generated stderr baselines.

## Risks
- Auxiliary crates/macros affect expansion context, so moving code can alter spans and hygiene.

## Test/Build Signals
- The file is expected to produce the annotated Clippy diagnostics under the UI test harness.
- The source contains 9 inline diagnostic expectation marker(s), which are the main oracle for stderr matching.
- Rustfix applicability is expected where the lint normally emits machine-applicable suggestions, unless individual spans are intentionally left unfixable.
- Key top-of-file directives include `//@aux-build:proc_macro_suspicious_else_formatting.rs`; `#![warn(clippy::suspicious_else_formatting, clippy::possible_missing_else)]`; `#![allow(`.

