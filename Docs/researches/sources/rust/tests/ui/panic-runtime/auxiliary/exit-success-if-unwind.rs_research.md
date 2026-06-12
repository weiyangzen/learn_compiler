# Research: sources/rust/tests/ui/panic-runtime/auxiliary/exit-success-if-unwind.rs

## Purpose

`sources/rust/tests/ui/panic-runtime/auxiliary/exit-success-if-unwind.rs` is a Rust UI test for panic runtime crate selection, linking, and strategy compatibility. As a default UI compile test, `exit-success-if-unwind.rs` preserves the compiler behavior exercised by its syntax, attributes, and expected diagnostics. The source evidence is compiletest metadata.

## Important APIs/Data Structures

Named Rust items include functions: `drop`, and `bar`; structs: `Bomb`.

Important attributes are `crate_type = "rlib"`.

## Control Flow

rustc parses and type-checks the top-level item set, with helper functions such as `drop`, and `bar` supplying the interesting bodies. The resulting compiletest mode is a default UI compile test.

## Dependencies

This test depends on the default rustc UI-test harness and the Rust standard prelude.

## Integration Points

It integrates with panic strategy selection, panic runtime crates, crate metadata, and linker compatibility checks.

## Risks

Key risks are panic strategy metadata and lang-item rules are target-sensitive and can fail differently across crates or targets.

## Test/Build Signals

Compiletest directives include `no-prefer-dynamic`. Useful signals: compiletest should classify this as a default UI compile test; the header directives must be preserved because they set flags, revisions, target filters, auxiliary crates, or run mode.
