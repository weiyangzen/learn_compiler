# Research: sources/rust-clippy/tests/ui/swap_with_temporary.rs

## Purpose
This Rust Clippy UI test exercises manual swaps through temporaries. It enables or otherwise targets `clippy::swap_with_temporary` and uses `sources/rust-clippy/tests/ui/swap_with_temporary.rs` as a regression fixture for Clippy diagnostics, suggestions, and false-positive boundaries. At 120 line(s), this is a focused regression fixture.

## Important APIs/Data Structures
- Relevant library/type surface visible in the fixture: `Vec`, `String`, `Option`, `Mutex`.
- Frequent method-call surface: `.unwrap()` (6), `.lock()` (4), `.get_mut()` (1).
- Local declarations that shape the fixture: `fn func() -> String {`; `fn func_returning_refmut(s: &mut String) -> &mut String {`; `fn main() {`; `macro_rules! mac {`; `struct S {`; `fn dont_lint_those(s: &mut S, v: &mut [String], w: Option<&mut String>) {`; `fn issue15166() {`; `struct A {`.
- Lint configuration references: `clippy::swap_with_temporary`.

## Control Flow
- Execution or checking enters through `func`; the UI harness compiles the whole file and validates diagnostics rather than relying on runtime assertions.
- The covered control/expression patterns include `for` loops (3); swap-like operations (32).
- Annotated lines use `//~` expectations near the triggering expressions; there are 11 such marker(s).
- The `main` function groups positive and negative examples so type checking sees realistic expression contexts.

## Dependencies
- Imports/external crate declarations: `use std::mem::swap;` `use std::sync::Mutex;` `use std::sync::Mutex;`
- The main dependency is the Clippy UI test harness, which interprets `//@` directives and `//~` annotations during compiletest runs.

## Integration Points
- The report target corresponds to the UI fixture path `sources/rust-clippy/tests/ui/swap_with_temporary.rs`; expected stderr/rustfix artifacts are normally resolved by Clippy compiletest using the same basename.
- It integrates with the lint implementation(s) for `clippy::swap_with_temporary`, including suggestion applicability where relevant.
- Integration success means the emitted diagnostics continue to match the inline annotations and generated stderr baselines.

## Risks
- The main risk is weakening the fixture by removing the exact syntactic pattern the lint is meant to recognize.

## Test/Build Signals
- The file is expected to produce the annotated Clippy diagnostics under the UI test harness.
- The source contains 11 inline diagnostic expectation marker(s), which are the main oracle for stderr matching.
- Rustfix applicability is expected where the lint normally emits machine-applicable suggestions, unless individual spans are intentionally left unfixable.
- Key top-of-file directives include `#![warn(clippy::swap_with_temporary)]`.

