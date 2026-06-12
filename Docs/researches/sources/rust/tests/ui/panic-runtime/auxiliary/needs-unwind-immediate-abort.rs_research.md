# Research: sources/rust/tests/ui/panic-runtime/auxiliary/needs-unwind-immediate-abort.rs

## Purpose

`sources/rust/tests/ui/panic-runtime/auxiliary/needs-unwind-immediate-abort.rs` is a Rust UI test for panic runtime crate selection, linking, and strategy compatibility. As a default UI compile test, `needs-unwind-immediate-abort.rs` preserves the compiler behavior exercised by its syntax, attributes, and expected diagnostics. The source evidence is notable tokens such as `unwind`, `no_std`, `no_core`, `compile-flags`, and `feature(`; compiletest metadata.

## Important APIs/Data Structures

Named Rust items include functions: `foo`, and `bar`.

Important attributes are `crate_type = "rlib"`, `feature(no_core)`, `no_std`, `no_core`, and `inline`.

External crate declarations include `minicore`.

Semantic focus terms are `unwind`, `no_std`, `no_core`, `compile-flags`, and `feature(`.

## Control Flow

rustc parses and type-checks the top-level item set, with helper functions such as `foo`, and `bar` supplying the interesting bodies. The resulting compiletest mode is a default UI compile test.

## Dependencies

This test depends on declared external crates `minicore`; harness configuration `compile-flags:-C panic=unwind`; core/lang-item availability instead of the full standard library; the panic runtime and libstd panic APIs.

## Integration Points

It integrates with panic strategy selection, panic runtime crates, crate metadata, and linker compatibility checks.

## Risks

Key risks are panic strategy metadata and lang-item rules are target-sensitive and can fail differently across crates or targets; unstable feature gates may be renamed, stabilized, or removed.

## Test/Build Signals

Compiletest directives include `compile-flags:-C panic=unwind`; `no-prefer-dynamic`; `add-minicore`. Useful signals: compiletest should classify this as a default UI compile test; the header directives must be preserved because they set flags, revisions, target filters, auxiliary crates, or run mode.
