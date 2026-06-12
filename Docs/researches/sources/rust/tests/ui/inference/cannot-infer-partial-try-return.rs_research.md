# Research: sources/rust/tests/ui/inference/cannot-infer-partial-try-return.rs

## Purpose

`sources/rust/tests/ui/inference/cannot-infer-partial-try-return.rs` is a compile-fail UI test with inline diagnostics in the Rust compiler UI suite focused on type inference and diagnostic recovery. Its purpose is to lock down parser, resolver, type-checker, lint, or diagnostic behavior for the scenario named by `cannot-infer-partial-try-return.rs`.

## Important APIs and Data Structures

- Named types and traits: `QualifiedError`.
- Impl blocks exercise receiver, trait, or coherence resolution for `From<E> for QualifiedError<T> where E: std::error::Error, T: From<E>,`.
- Functions and entry points include `from`, `infallible`, `main`.

## Control Flow

Compilation starts from the crate root and, for run-pass tests, `main` executes the constructed expressions or assertions after name resolution and type checking succeed. The compile-fail path is anchored by 1 `ERROR` marker, which the UI harness compares against expected stderr output.

## Dependencies

- It depends on standard library paths and prelude behavior.

## Integration Points

The report target integrates with Rust’s `tests/ui` compiletest harness as a compile-fail UI test with inline diagnostics. Expected diagnostics are maintained in sibling stderr files such as `sources/rust/tests/ui/inference/cannot-infer-partial-try-return.stderr`. Compiler subsystems touched include parsing/attribute handling, macro expansion when present, name resolution, type checking, lints, and diagnostic rendering.

## Risks

- Behavior is intentionally narrow: small edits can change the type inference and diagnostic recovery regression signal or invalidate expected diagnostics.
- Diagnostic wording, span labels, and suggestions are part of the contract and may require stderr updates when compiler messages intentionally change.

## Test and Build Signals

- Primary signal: compiletest should classify this as a compile-fail UI test with inline diagnostics and compare any expected diagnostics/output for `sources/rust/tests/ui/inference/cannot-infer-partial-try-return.rs`.
- Inline diagnostic density: 1 `ERROR` marker.
