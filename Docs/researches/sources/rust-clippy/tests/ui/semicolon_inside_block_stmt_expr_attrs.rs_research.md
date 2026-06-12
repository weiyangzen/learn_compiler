# Research: sources/rust-clippy/tests/ui/semicolon_inside_block_stmt_expr_attrs.rs

## Purpose
This Rust Clippy UI test exercises inner semicolon placement inside block expressions. It enables or otherwise targets `clippy::no_effect`, `clippy::semicolon_inside_block` and uses `sources/rust-clippy/tests/ui/semicolon_inside_block_stmt_expr_attrs.rs` as a regression fixture for Clippy diagnostics, suggestions, and false-positive boundaries. At 11 line(s), this is a compact regression fixture.

## Important APIs/Data Structures
- Local declarations that shape the fixture: `pub fn issue15388() {`.
- Lint configuration references: `clippy::no_effect`, `clippy::semicolon_inside_block`.

## Control Flow
- Execution or checking enters through `issue15388`; the UI harness compiles the whole file and validates diagnostics rather than relying on runtime assertions.
- Annotated lines use `//~` expectations near the triggering expressions; there are 1 such marker(s).

## Dependencies
- Feature/no-std directives: #![feature(stmt_expr_attributes)].
- The main dependency is the Clippy UI test harness, which interprets `//@` directives and `//~` annotations during compiletest runs.

## Integration Points
- The report target corresponds to the UI fixture path `sources/rust-clippy/tests/ui/semicolon_inside_block_stmt_expr_attrs.rs`; expected stderr/rustfix artifacts are normally resolved by Clippy compiletest using the same basename.
- It integrates with the lint implementation(s) for `clippy::no_effect`, `clippy::semicolon_inside_block`, including suggestion applicability where relevant.
- Integration success means the emitted diagnostics continue to match the inline annotations and generated stderr baselines.

## Risks
- The main risk is weakening the fixture by removing the exact syntactic pattern the lint is meant to recognize.

## Test/Build Signals
- The file is expected to produce the annotated Clippy diagnostics under the UI test harness.
- The source contains 1 inline diagnostic expectation marker(s), which are the main oracle for stderr matching.
- Rustfix applicability is expected where the lint normally emits machine-applicable suggestions, unless individual spans are intentionally left unfixable.
- Compiler feature signals: #![feature(stmt_expr_attributes)].
- Key top-of-file directives include `#![feature(stmt_expr_attributes)]`; `#![allow(clippy::no_effect)]`; `#![warn(clippy::semicolon_inside_block)]`.

