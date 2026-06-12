# Research: sources/rust/tests/ui/inline-const/expr-unsafe.rs

## Purpose

`sources/rust/tests/ui/inline-const/expr-unsafe.rs` is a passing UI test in the Rust compiler UI suite focused on inline const expression semantics. Its purpose is to lock down parser, resolver, type-checker, lint, or diagnostic behavior for the scenario named by `expr-unsafe.rs`.

## Important APIs and Data Structures

- Functions and entry points include `require_unsafe`, `main`.
- Constants/statics include `unsafe`.

## Control Flow

Compilation starts from the crate root and, for run-pass tests, `main` executes the constructed expressions or assertions after name resolution and type checking succeed. The compile-fail path is anchored by no inline diagnostic markers, which the UI harness compares against expected stderr output.

## Dependencies

- Dependencies are limited to rustc UI-test infrastructure and the Rust standard/prelude environment implied by the crate edition.

## Integration Points

The report target integrates with Rust’s `tests/ui` compiletest harness as a passing UI test. Expected diagnostics are maintained in sibling stderr files such as `sources/rust/tests/ui/inline-const/expr-unsafe-err.stderr`, `sources/rust/tests/ui/inline-const/expr-unsafe.stderr`. Compiler subsystems touched include parsing/attribute handling, macro expansion when present, name resolution, type checking, lints, and diagnostic rendering.

## Risks

- Behavior is intentionally narrow: small edits can change the inline const expression semantics regression signal or invalidate expected diagnostics.
- Diagnostic wording, span labels, and suggestions are part of the contract and may require stderr updates when compiler messages intentionally change.
- Unsafe or intrinsic examples may compile while still depending on strict type-size, ABI, stability, or const-eval rules.

## Test and Build Signals

- Primary signal: compiletest should classify this as a passing UI test and compare any expected diagnostics/output for `sources/rust/tests/ui/inline-const/expr-unsafe.rs`.
- Inline diagnostic density: no inline diagnostic markers.
- A successful run/check/build without stderr drift is the expected outcome.
