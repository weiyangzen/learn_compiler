# Research: sources/rust/tests/pretty/autodiff/trait.rs

## Purpose

`sources/rust/tests/pretty/autodiff/trait.rs` is a rustc pretty-printer regression input for `trait` syntax. It exercises parsing, AST/HIR pretty output, and round-trip formatting for this focused language surface rather than providing a reusable library. It also covers the experimental autodiff attributes and their pretty-printed representation.

## Important APIs and Data Structures

- function `f`
- function `main`
- struct `Foo`
- trait `MyTrait`
- impl `MyTrait`
- imports `std::autodiff::autodiff_reverse`
- macro calls `dbg!`

## Control Flow

`main` is the compile/run entry point, but most behavior is static syntax coverage for the pretty-printer.

Compiletest directives include `//@ compile-flags: -Zautodiff=Enable -Zautodiff=NoPostopt -C opt-level=3 -Clto=fat`, `//@ no-prefer-dynamic`, `//@ needs-enzyme`, selecting the pretty mode, exact-output comparison, auxiliary crates, or revisions.

The important control path is rustc parsing the file, pretty-printing the selected representation, and comparing the result with the expected pretty output or a self-round-trip.

## Dependencies

Compiler-facing dependencies are `autodiff`, `core_intrinsics`, `rustc_attrs`. Local imports exercise path formatting through `std::autodiff::autodiff_reverse`.

## Integration Points

The file integrates with the `tests/pretty` compiletest suite. It is selected by compiletest, optionally paired with `.pp` expected output or auxiliary builds, and contributes coverage for rustc's AST/HIR pretty printer.

## Risks

The main risk is formatting drift: small parser, precedence, attribute, comment, or whitespace changes can alter expected output and mask a regression in round-trip stability. Files that encode ambiguous expressions or comments are especially sensitive to parenthesization and token spacing.

## Test and Build Signals

Useful signals are a passing `pretty` compiletest for `trait.rs`, successful parsing under the listed directives, and stable regenerated pretty output. For HIR cases, the signal is that HIR pretty output keeps the intended lowered structure without losing attributes or syntax markers.
