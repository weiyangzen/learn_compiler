# Research: sources/rust-clippy/tests/ui/string_add.rs

## Purpose
This Rust Clippy UI test exercises string concatenation assignments and `push_str` alternatives. It enables or otherwise targets `clippy::string_add`, `clippy::assign_op_pattern`, `clippy::string_add_assign` and uses `sources/rust-clippy/tests/ui/string_add.rs` as a regression fixture for Clippy diagnostics, suggestions, and false-positive boundaries. At 31 line(s), this is a compact regression fixture.

## Important APIs/Data Structures
- Relevant library/type surface visible in the fixture: `String`.
- Frequent method-call surface: `.to_owned()` (1).
- Local declarations that shape the fixture: `fn main() {`.
- Lint configuration references: `clippy::string_add`, `clippy::assign_op_pattern`, `clippy::string_add_assign`.

## Control Flow
- Execution or checking enters through `main`; the UI harness compiles the whole file and validates diagnostics rather than relying on runtime assertions.
- The covered control/expression patterns include `for` loops (1); `to_owned` calls (1).
- Annotated lines use `//~` expectations near the triggering expressions; there are 2 such marker(s).
- The `main` function groups positive and negative examples so type checking sees realistic expression contexts.

## Dependencies
- Imports/external crate declarations: `extern crate proc_macros;` `use proc_macros::external;`
- Auxiliary UI-test crates: `//@aux-build:proc_macros.rs`.
- The main dependency is the Clippy UI test harness, which interprets `//@` directives and `//~` annotations during compiletest runs.

## Integration Points
- The report target corresponds to the UI fixture path `sources/rust-clippy/tests/ui/string_add.rs`; expected stderr/rustfix artifacts are normally resolved by Clippy compiletest using the same basename.
- It integrates with the lint implementation(s) for `clippy::string_add`, `clippy::assign_op_pattern`, `clippy::string_add_assign`, including suggestion applicability where relevant.
- Integration success means the emitted diagnostics continue to match the inline annotations and generated stderr baselines.

## Risks
- Auxiliary crates/macros affect expansion context, so moving code can alter spans and hygiene.

## Test/Build Signals
- The file is expected to produce the annotated Clippy diagnostics under the UI test harness.
- The source contains 2 inline diagnostic expectation marker(s), which are the main oracle for stderr matching.
- Rustfix applicability is expected where the lint normally emits machine-applicable suggestions, unless individual spans are intentionally left unfixable.
- Key top-of-file directives include `//@aux-build:proc_macros.rs`.

