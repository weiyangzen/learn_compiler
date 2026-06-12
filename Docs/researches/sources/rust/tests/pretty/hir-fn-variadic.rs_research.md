# Research: sources/rust/tests/pretty/hir-fn-variadic.rs

## Purpose

`sources/rust/tests/pretty/hir-fn-variadic.rs` is a rustc pretty-printer regression input for `hir-fn-variadic` syntax. It exercises parsing, AST/HIR pretty output, and round-trip formatting for this focused language surface rather than providing a reusable library. The file is specifically aimed at HIR pretty-printing behavior.

## Important APIs and Data Structures

- function `foo`
- function `bar`
- function `main`
- function `g1`
- function `g2`
- function `g3`
- function `g4`
- function `g5`

## Control Flow

`main` is the compile/run entry point, but most behavior is static syntax coverage for the pretty-printer.

Compiletest directives include `//@ pretty-compare-only`, `//@ pretty-mode:hir`, `//@ pp-exact:hir-fn-variadic.pp`, selecting the pretty mode, exact-output comparison, auxiliary crates, or revisions.

The important control path is rustc parsing the file, pretty-printing the selected representation, and comparing the result with the expected pretty output or a self-round-trip.

## Dependencies

Compiler-facing dependencies are `c_variadic`. Unsafe or FFI syntax is present and depends on rustc preserving those markers during printing.

## Integration Points

The file integrates with the `tests/pretty` compiletest suite. It is selected by compiletest, optionally paired with `.pp` expected output or auxiliary builds, and contributes coverage for rustc's AST/HIR pretty printer.

## Risks

The main risk is formatting drift: small parser, precedence, attribute, comment, or whitespace changes can alter expected output and mask a regression in round-trip stability. Files that encode ambiguous expressions or comments are especially sensitive to parenthesization and token spacing.

## Test and Build Signals

Useful signals are a passing `pretty` compiletest for `hir-fn-variadic.rs`, successful parsing under the listed directives, and stable regenerated pretty output. For HIR cases, the signal is that HIR pretty output keeps the intended lowered structure without losing attributes or syntax markers.
