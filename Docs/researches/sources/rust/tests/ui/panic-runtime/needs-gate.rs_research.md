# Research: sources/rust/tests/ui/panic-runtime/needs-gate.rs

## Purpose

`sources/rust/tests/ui/panic-runtime/needs-gate.rs` is a Rust UI test for panic runtime crate selection, linking, and strategy compatibility. As a compile-fail diagnostic test, `needs-gate.rs` preserves the compiler behavior exercised by its syntax, attributes, and expected diagnostics. The source evidence is notable tokens such as `panic_runtime`, `needs_panic_runtime`, and `test`; inline expected diagnostics for ERROR.

## Important APIs/Data Structures

Named Rust items include functions: `main`.

Important attributes are `panic_runtime`, and `needs_panic_runtime`.

Semantic focus terms are `panic_runtime`, `needs_panic_runtime`, and `test`.

## Control Flow

Execution enters `main`, then exercises the declarations and expressions in the file in the order written. Expected diagnostics anchor the flow at annotated spans, including `is an experimental feature`. The resulting compiletest mode is a compile-fail diagnostic test.

## Dependencies

This test depends on the default rustc UI-test harness and the Rust standard prelude.

## Integration Points

It integrates with panic strategy selection, panic runtime crates, crate metadata, and linker compatibility checks.

## Risks

Key risks are diagnostic wording or span drift can break the test even when the underlying compiler behavior is still correct; panic strategy metadata and lang-item rules are target-sensitive and can fail differently across crates or targets.

## Test/Build Signals

No compiletest header directives are present, so the file relies on default UI-test behavior and inline diagnostic annotations if any. Useful signals: compiletest should classify this as a compile-fail diagnostic test; 2 inline diagnostic annotation(s) should continue to match rustc output.
