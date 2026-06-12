# Research: sources/rust/tests/ui/inline-const/const-expr-generic-err.rs

## Purpose

`sources/rust/tests/ui/inline-const/const-expr-generic-err.rs` is a compile-fail UI test with inline diagnostics in the Rust compiler UI suite focused on inline const expression semantics. Its purpose is to lock down parser, resolver, type-checker, lint, or diagnostic behavior for the scenario named by `const-expr-generic-err.rs`.

## Important APIs and Data Structures

- Functions and entry points include `foo`, `bar`, `main`.
- Constants/statics include `N`.

## Control Flow

Compilation starts from the crate root and, for run-pass tests, `main` executes the constructed expressions or assertions after name resolution and type checking succeed. The compile-fail path is anchored by 2 `ERROR` markers, which the UI harness compares against expected stderr output.

## Dependencies

- It depends on standard library paths and prelude behavior.

## Integration Points

The report target integrates with Rust’s `tests/ui` compiletest harness as a compile-fail UI test with inline diagnostics. Expected diagnostics are maintained in sibling stderr files such as `sources/rust/tests/ui/inline-const/const-expr-generic-err2.stderr`, `sources/rust/tests/ui/inline-const/const-expr-generic-err.stderr`. Compiler subsystems touched include parsing/attribute handling, macro expansion when present, name resolution, type checking, lints, and diagnostic rendering.

## Risks

- Behavior is intentionally narrow: small edits can change the inline const expression semantics regression signal or invalidate expected diagnostics.
- Diagnostic wording, span labels, and suggestions are part of the contract and may require stderr updates when compiler messages intentionally change.

## Test and Build Signals

- Primary signal: compiletest should classify this as a compile-fail UI test with inline diagnostics and compare any expected diagnostics/output for `sources/rust/tests/ui/inline-const/const-expr-generic-err.rs`.
- Inline diagnostic density: 2 `ERROR` markers.
