# Research: sources/rust/tests/ui/infinite/infinite-recursion-const-fn.rs

## Purpose

`sources/rust/tests/ui/infinite/infinite-recursion-const-fn.rs` is a compile-fail UI test with inline diagnostics in the Rust compiler UI suite focused on recursive type, macro, or autoderef termination. Its purpose is to lock down parser, resolver, type-checker, lint, or diagnostic behavior for the scenario named by `infinite-recursion-const-fn.rs`.

## Important APIs and Data Structures

- Functions and entry points include `a`, `b`, `main`.
- Constants/statics include `fn`, `ARR`.

## Control Flow

Compilation starts from the crate root and, for run-pass tests, `main` executes the constructed expressions or assertions after name resolution and type checking succeed. The compile-fail path is anchored by 1 `ERROR` marker, which the UI harness compares against expected stderr output.

## Dependencies

- Dependencies are limited to rustc UI-test infrastructure and the Rust standard/prelude environment implied by the crate edition.

## Integration Points

The report target integrates with Rust’s `tests/ui` compiletest harness as a compile-fail UI test with inline diagnostics. Expected diagnostics are maintained in sibling stderr files such as `sources/rust/tests/ui/infinite/infinite-recursion-const-fn.stderr`. Compiler subsystems touched include parsing/attribute handling, macro expansion when present, name resolution, type checking, lints, and diagnostic rendering.

## Risks

- Behavior is intentionally narrow: small edits can change the recursive type, macro, or autoderef termination regression signal or invalidate expected diagnostics.
- Diagnostic wording, span labels, and suggestions are part of the contract and may require stderr updates when compiler messages intentionally change.

## Test and Build Signals

- Primary signal: compiletest should classify this as a compile-fail UI test with inline diagnostics and compare any expected diagnostics/output for `sources/rust/tests/ui/infinite/infinite-recursion-const-fn.rs`.
- Inline diagnostic density: 1 `ERROR` marker.
