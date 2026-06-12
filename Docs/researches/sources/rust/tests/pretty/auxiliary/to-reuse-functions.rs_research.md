# Research: sources/rust/tests/pretty/auxiliary/to-reuse-functions.rs

## Purpose

`sources/rust/tests/pretty/auxiliary/to-reuse-functions.rs` is a rustc pretty-printer regression input for `to-reuse-functions` syntax. It exercises parsing, AST/HIR pretty output, and round-trip formatting for this focused language surface rather than providing a reusable library.

## Important APIs and Data Structures

- function `unsafe_fn_extern`
- function `extern_fn_extern`
- function `const_fn_extern`
- function `async_fn_extern`
- constant `fn`

## Control Flow

There is no meaningful runtime entry point; compiletest feeds the source to rustc's pretty-printer.

Compiletest directives include `//@ edition:2021`, selecting the pretty mode, exact-output comparison, auxiliary crates, or revisions.

The important control path is rustc parsing the file, pretty-printing the selected representation, and comparing the result with the expected pretty output or a self-round-trip.

## Dependencies

Compiler-facing dependencies are no explicit crate feature gate. As an auxiliary pretty-test crate, it is consumed by neighboring tests through compiletest `aux-build` directives. Unsafe or FFI syntax is present and depends on rustc preserving those markers during printing.

## Integration Points

The file integrates with the `tests/pretty` compiletest suite. It is selected by compiletest, optionally paired with `.pp` expected output or auxiliary builds, and contributes coverage for rustc's AST/HIR pretty printer.

## Risks

The main risk is formatting drift: small parser, precedence, attribute, comment, or whitespace changes can alter expected output and mask a regression in round-trip stability. Files that encode ambiguous expressions or comments are especially sensitive to parenthesization and token spacing.

## Test and Build Signals

Useful signals are a passing `pretty` compiletest for `to-reuse-functions.rs`, successful parsing under the listed directives, and stable regenerated pretty output. For HIR cases, the signal is that HIR pretty output keeps the intended lowered structure without losing attributes or syntax markers.
