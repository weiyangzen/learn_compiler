# Research: sources/rust/tests/pretty/delegation-inherit-attributes.rs

## Purpose

`sources/rust/tests/pretty/delegation-inherit-attributes.rs` is a rustc pretty-printer regression input for `delegation-inherit-attributes` syntax. It exercises parsing, AST/HIR pretty output, and round-trip formatting for this focused language surface rather than providing a reusable library.

## Important APIs and Data Structures

- function `foo`
- function `foo_no_reason`
- function `bar`
- function `main`
- struct `X`
- trait `T`
- impl `T`

## Control Flow

`main` is the compile/run entry point, but most behavior is static syntax coverage for the pretty-printer.

Compiletest directives include `//@ edition:2021`, `//@ aux-crate:to_reuse_functions=to-reuse-functions.rs`, `//@ pretty-mode:hir`, `//@ pretty-compare-only`, `//@ pp-exact:delegation-inherit-attributes.pp`, selecting the pretty mode, exact-output comparison, auxiliary crates, or revisions.

The important control path is rustc parsing the file, pretty-printing the selected representation, and comparing the result with the expected pretty output or a self-round-trip.

## Dependencies

Compiler-facing dependencies are `fn_delegation`. External crate declarations include `to_reuse_functions`. Unsafe or FFI syntax is present and depends on rustc preserving those markers during printing.

## Integration Points

The file integrates with the `tests/pretty` compiletest suite. It is selected by compiletest, optionally paired with `.pp` expected output or auxiliary builds, and contributes coverage for rustc's AST/HIR pretty printer.

## Risks

The main risk is formatting drift: small parser, precedence, attribute, comment, or whitespace changes can alter expected output and mask a regression in round-trip stability. Files that encode ambiguous expressions or comments are especially sensitive to parenthesization and token spacing.

## Test and Build Signals

Useful signals are a passing `pretty` compiletest for `delegation-inherit-attributes.rs`, successful parsing under the listed directives, and stable regenerated pretty output. For HIR cases, the signal is that HIR pretty output keeps the intended lowered structure without losing attributes or syntax markers.
