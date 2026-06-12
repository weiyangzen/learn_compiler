# Research: sources/rust/tests/ui/unpretty/interpolation-expanded.rs

## Purpose

`sources/rust/tests/ui/unpretty/interpolation-expanded.rs` is a rustc UI test focused on rustc unpretty/HIR/MIR/AST pretty-printing output stability. It provides positive compile-pass coverage for the source pattern named by `interpolation-expanded.rs`. The file-level comments state the scenario as: This test covers the AST pretty-printer's insertion of parentheses in some macro metavariable edge cases. Synthetic parentheses (i.e. not appearing in the syntax tree) need to be printed in order for the printed code to be valid Rust syntax. We also test negative cases: the pretty-printer should not be synthesizing parentheses indiscriminately; only where necessary.

## Important APIs/Data Structures

Important declared items are `macro_rules! expr`, `macro_rules! stmt`, `fn break_labeled_loop`, `macro_rules! breaking`, `fn if_let`, `macro_rules! if_let`, `struct Struct`, `fn let_else`, `fn local`, `macro_rules! let_expr_minus_one`, plus 8 more. Imports and external crate hooks are only the Rust prelude and local declarations are used. The source also exercises no special surface syntax beyond the listed items.

## Control Flow

Compiletest drives the file as a crate-level compilation case; most behavior is exercised during parsing, resolution, type checking, borrow checking, or lowering. The visible item graph includes `macro_rules! expr`, `macro_rules! stmt`, `fn break_labeled_loop`, `macro_rules! breaking`, `fn if_let`, `macro_rules! if_let`, plus 12 more. The expected end state is successful compilation without necessarily running the binary.

## Dependencies

Edition directives: `edition:2024`. Configuration directives: `compile-flags: -Zunpretty=expanded`. The file is otherwise self-contained and relies on rustc UI harness semantics plus the Rust prelude.

## Integration Points

The file integrates with the Rust compiler UI test suite at `tests/ui/unpretty/interpolation-expanded.rs`. Compiletest reads the directives (`compile-flags: -Zunpretty=expanded`, `edition:2024`, `check-pass`), compiles the crate with the requested mode, and compares success, runtime behavior, or diagnostics against checked expectations. It is relevant to compiler components responsible for rustc unpretty/HIR/MIR/AST pretty-printing output stability.

## Risks

Macro expansion can hide the original source span, so fixes must preserve diagnostics at the user-facing invocation site.

## Test/Build Signals

Compiletest directives: `compile-flags: -Zunpretty=expanded`, `edition:2024`, `check-pass`. Inline diagnostic markers: none. For local validation, run the Rust UI test harness on `sources/rust/tests/ui/unpretty/interpolation-expanded.rs` or compile the file with the directive-equivalent flags; success or stderr-baseline comparison is the main signal. The report was generated from this source file only and does not imply that the test was executed here.
