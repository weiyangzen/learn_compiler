# Research: sources/rust/tests/ui/inference/stmts-as-exp-105431.rs

## Purpose

`sources/rust/tests/ui/inference/stmts-as-exp-105431.rs` is a compile-fail UI test with inline diagnostics in the Rust compiler UI suite focused on type inference and diagnostic recovery. Its purpose is to lock down parser, resolver, type-checker, lint, or diagnostic behavior for the scenario named by `stmts-as-exp-105431.rs`.

## Important APIs and Data Structures

- Functions and entry points include `test_if`, `test_if_without_binding`, `test_match`, `test_match_match_without_binding`, `test_match_arm_different_types`, `test_if_match_mixed`, `test_if_match_mixed_failed`, `main`.

## Control Flow

Compilation starts from the crate root and, for run-pass tests, `main` executes the constructed expressions or assertions after name resolution and type checking succeed. The compile-fail path is anchored by 9 `ERROR` markers, which the UI harness compares against expected stderr output.

## Dependencies

- Dependencies are limited to rustc UI-test infrastructure and the Rust standard/prelude environment implied by the crate edition.

## Integration Points

The report target integrates with Rust’s `tests/ui` compiletest harness as a compile-fail UI test with inline diagnostics. Expected diagnostics are maintained in sibling stderr files such as `sources/rust/tests/ui/inference/stmts-as-exp-105431.stderr`. Compiler subsystems touched include parsing/attribute handling, macro expansion when present, name resolution, type checking, lints, and diagnostic rendering.

## Risks

- Behavior is intentionally narrow: small edits can change the type inference and diagnostic recovery regression signal or invalidate expected diagnostics.
- Diagnostic wording, span labels, and suggestions are part of the contract and may require stderr updates when compiler messages intentionally change.

## Test and Build Signals

- Primary signal: compiletest should classify this as a compile-fail UI test with inline diagnostics and compare any expected diagnostics/output for `sources/rust/tests/ui/inference/stmts-as-exp-105431.rs`.
- Inline diagnostic density: 9 `ERROR` markers.
