# Research: sources/rust/tests/ui/panic-runtime/auxiliary/needs-unwind.rs

## Purpose

`sources/rust/tests/ui/panic-runtime/auxiliary/needs-unwind.rs` is a Rust UI test for panic runtime crate selection, linking, and strategy compatibility. As a default UI compile test, `needs-unwind.rs` preserves the compiler behavior exercised by its syntax, attributes, and expected diagnostics. The source evidence is notable tokens such as `unwind`, `no_std`, and `compile-flags`; compiletest metadata.

## Important APIs/Data Structures

Named Rust items include functions: `foo`, and `bar`.

Important attributes are `crate_type = "rlib"`, and `no_std`.

Semantic focus terms are `unwind`, `no_std`, and `compile-flags`.

## Control Flow

rustc parses and type-checks the top-level item set, with helper functions such as `foo`, and `bar` supplying the interesting bodies. The resulting compiletest mode is a default UI compile test.

## Dependencies

This test depends on harness configuration `compile-flags:-C panic=unwind`; core/lang-item availability instead of the full standard library; the panic runtime and libstd panic APIs.

## Integration Points

It integrates with panic strategy selection, panic runtime crates, crate metadata, and linker compatibility checks.

## Risks

Key risks are panic strategy metadata and lang-item rules are target-sensitive and can fail differently across crates or targets.

## Test/Build Signals

Compiletest directives include `compile-flags:-C panic=unwind`; `no-prefer-dynamic`. Useful signals: compiletest should classify this as a default UI compile test; the header directives must be preserved because they set flags, revisions, target filters, auxiliary crates, or run mode.
