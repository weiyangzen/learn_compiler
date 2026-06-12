# Research: sources/rust/tests/pretty/pin-ergonomics-hir.rs

## Purpose

`sources/rust/tests/pretty/pin-ergonomics-hir.rs` is a rustc pretty-printer regression input for `pin-ergonomics-hir` syntax. It exercises parsing, AST/HIR pretty output, and round-trip formatting for this focused language surface rather than providing a reusable library. The file is specifically aimed at HIR pretty-printing behavior.

## Important APIs and Data Structures

- function `baz`
- function `baz_const`
- function `baz_lt`
- function `baz_const_lt`
- function `foo`
- function `foo_lt`
- function `foo_const`
- function `foo_const_lt`
- imports `std::pin::Pin`

## Control Flow

`main` is the compile/run entry point, but most behavior is static syntax coverage for the pretty-printer.

Compiletest directives include `//@ pretty-compare-only`, `//@ pretty-mode:hir`, `//@ pp-exact:pin-ergonomics-hir.pp`, selecting the pretty mode, exact-output comparison, auxiliary crates, or revisions.

The important control path is rustc parsing the file, pretty-printing the selected representation, and comparing the result with the expected pretty output or a self-round-trip.

## Dependencies

Compiler-facing dependencies are `pin_ergonomics`. Local imports exercise path formatting through `std::pin::Pin`.

## Integration Points

The file integrates with the `tests/pretty` compiletest suite. It is selected by compiletest, optionally paired with `.pp` expected output or auxiliary builds, and contributes coverage for rustc's AST/HIR pretty printer.

## Risks

The main risk is formatting drift: small parser, precedence, attribute, comment, or whitespace changes can alter expected output and mask a regression in round-trip stability. Files that encode ambiguous expressions or comments are especially sensitive to parenthesization and token spacing.

## Test and Build Signals

Useful signals are a passing `pretty` compiletest for `pin-ergonomics-hir.rs`, successful parsing under the listed directives, and stable regenerated pretty output. For HIR cases, the signal is that HIR pretty output keeps the intended lowered structure without losing attributes or syntax markers.
