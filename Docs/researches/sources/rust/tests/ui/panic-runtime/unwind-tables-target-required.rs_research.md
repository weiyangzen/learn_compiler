# Research: sources/rust/tests/ui/panic-runtime/unwind-tables-target-required.rs

## Purpose

`sources/rust/tests/ui/panic-runtime/unwind-tables-target-required.rs` is a Rust UI test for panic runtime crate selection, linking, and strategy compatibility. As a compile-fail diagnostic test, `unwind-tables-target-required.rs` preserves the compiler behavior exercised by its syntax, attributes, and expected diagnostics. The source evidence is notable tokens such as `unwind`, `test`, and `compile-flags`; inline expected diagnostics for ERROR; compiletest metadata.

## Important APIs/Data Structures

Named Rust items include functions: `main`.

Semantic focus terms are `unwind`, `test`, and `compile-flags`.

## Control Flow

Execution enters `main`, then exercises the declarations and expressions in the file in the order written. Expected diagnostics anchor the flow at annotated spans, including `target requires unwind tables, they cannot be disabled with `-C force-unwind-tables=no``. The resulting compiletest mode is a compile-fail diagnostic test.

## Dependencies

This test depends on harness configuration `only-x86_64-pc-windows-msvc`, and `compile-flags: -C force-unwind-tables=no`; the panic runtime and libstd panic APIs.

## Integration Points

It integrates with panic strategy selection, panic runtime crates, crate metadata, and linker compatibility checks.

## Risks

Key risks are diagnostic wording or span drift can break the test even when the underlying compiler behavior is still correct; panic strategy metadata and lang-item rules are target-sensitive and can fail differently across crates or targets; target filters in compiletest directives must stay aligned with platform support.

## Test/Build Signals

Compiletest directives include `only-x86_64-pc-windows-msvc`; `compile-flags: -C force-unwind-tables=no`; `dont-check-compiler-stderr`. Useful signals: compiletest should classify this as a compile-fail diagnostic test; the header directives must be preserved because they set flags, revisions, target filters, auxiliary crates, or run mode; 1 inline diagnostic annotation(s) should continue to match rustc output.
