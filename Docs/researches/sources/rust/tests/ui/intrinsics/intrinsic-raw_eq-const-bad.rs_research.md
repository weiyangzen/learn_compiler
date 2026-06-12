# Research: sources/rust/tests/ui/intrinsics/intrinsic-raw_eq-const-bad.rs

## Purpose

`sources/rust/tests/ui/intrinsics/intrinsic-raw_eq-const-bad.rs` is a compile-fail UI test with inline diagnostics in the Rust compiler UI suite focused on compiler intrinsic typing, stability, and codegen contracts. Its purpose is to lock down parser, resolver, type-checker, lint, or diagnostic behavior for the scenario named by `intrinsic-raw_eq-const-bad.rs`.

## Important APIs and Data Structures

- Functions and entry points include `main`.
- Constants/statics include `RAW_EQ_PADDING`, `RAW_EQ_PTR`, `RAW_EQ_NOT_ALIGNED`.

## Control Flow

Compilation starts from the crate root and, for run-pass tests, `main` executes the constructed expressions or assertions after name resolution and type checking succeed. The compile-fail path is anchored by 3 `ERROR` markers, which the UI harness compares against expected stderr output.

## Dependencies

- It depends on standard library paths and prelude behavior.

## Integration Points

The report target integrates with Rust’s `tests/ui` compiletest harness as a compile-fail UI test with inline diagnostics. Expected diagnostics are maintained in sibling stderr files such as `sources/rust/tests/ui/intrinsics/intrinsic-raw_eq-const-bad.stderr`. Compiler subsystems touched include parsing/attribute handling, macro expansion when present, name resolution, type checking, lints, and diagnostic rendering.

## Risks

- Behavior is intentionally narrow: small edits can change the compiler intrinsic typing, stability, and codegen contracts regression signal or invalidate expected diagnostics.
- Diagnostic wording, span labels, and suggestions are part of the contract and may require stderr updates when compiler messages intentionally change.
- Unsafe or intrinsic examples may compile while still depending on strict type-size, ABI, stability, or const-eval rules.

## Test and Build Signals

- Primary signal: compiletest should classify this as a compile-fail UI test with inline diagnostics and compare any expected diagnostics/output for `sources/rust/tests/ui/intrinsics/intrinsic-raw_eq-const-bad.rs`.
- Inline diagnostic density: 3 `ERROR` markers.
