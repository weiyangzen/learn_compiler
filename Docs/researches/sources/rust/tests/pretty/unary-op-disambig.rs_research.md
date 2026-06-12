# Research: sources/rust/tests/pretty/unary-op-disambig.rs

## Purpose

`sources/rust/tests/pretty/unary-op-disambig.rs` is a rustc pretty-printer regression input for `unary-op-disambig` syntax. It exercises parsing, AST/HIR pretty output, and round-trip formatting for this focused language surface rather than providing a reusable library.

## Important APIs and Data Structures

- function `f`
- function `block_semi`
- function `block_nosemi`
- function `if_semi`
- function `if_nosemi`
- function `alt_semi`
- function `alt_no_semi`
- function `stmt`

## Control Flow

There is no meaningful runtime entry point; compiletest feeds the source to rustc's pretty-printer.

Compiletest directives include `//@ compile-flags: --crate-type=lib`, selecting the pretty mode, exact-output comparison, auxiliary crates, or revisions.

The important control path is rustc parsing the file, pretty-printing the selected representation, and comparing the result with the expected pretty output or a self-round-trip.

## Dependencies

Compiler-facing dependencies are no explicit crate feature gate.

## Integration Points

The file integrates with the `tests/pretty` compiletest suite. It is selected by compiletest, optionally paired with `.pp` expected output or auxiliary builds, and contributes coverage for rustc's AST/HIR pretty printer.

## Risks

The main risk is formatting drift: small parser, precedence, attribute, comment, or whitespace changes can alter expected output and mask a regression in round-trip stability. Files that encode ambiguous expressions or comments are especially sensitive to parenthesization and token spacing.

## Test and Build Signals

Useful signals are a passing `pretty` compiletest for `unary-op-disambig.rs`, successful parsing under the listed directives, and stable regenerated pretty output. For HIR cases, the signal is that HIR pretty output keeps the intended lowered structure without losing attributes or syntax markers.
