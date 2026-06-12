# Research: sources/rust/tests/ui/panic-runtime/incompatible-type.rs

## Purpose

`sources/rust/tests/ui/panic-runtime/incompatible-type.rs` is a Rust UI test for panic runtime crate selection, linking, and strategy compatibility. As a build-pass compilation test, `incompatible-type.rs` preserves the compiler behavior exercised by its syntax, attributes, and expected diagnostics. The source evidence is notable tokens such as `panic_runtime`, `no_std`, `test`, `compile-flags`, `build-pass`, and `feature(`; compiletest metadata.

## Important APIs/Data Structures

Named Rust items include functions: `drop`, `test`, and `rust_eh_personality`; structs: `DropMe`.

Important attributes are `no_std`, `panic_runtime`, `feature(panic_runtime)`, `feature(rustc_attrs)`, and `rustc_std_internal_symbol`.

Semantic focus terms are `panic_runtime`, `no_std`, `test`, `compile-flags`, `build-pass`, `feature(`, `unsafe`, and `extern "C"`.

## Control Flow

rustc parses and type-checks the top-level item set, with helper functions such as `drop`, `test`, and `rust_eh_personality` supplying the interesting bodies. The resulting compiletest mode is a build-pass compilation test.

## Dependencies

This test depends on harness configuration `compile-flags: --crate-type=lib -Ccodegen-units=1`; core/lang-item availability instead of the full standard library.

## Integration Points

It integrates with panic strategy selection, panic runtime crates, crate metadata, and linker compatibility checks.

## Risks

Key risks are panic strategy metadata and lang-item rules are target-sensitive and can fail differently across crates or targets; unstable feature gates may be renamed, stabilized, or removed.

## Test/Build Signals

Compiletest directives include `build-pass`; `compile-flags: --crate-type=lib -Ccodegen-units=1`. Useful signals: compiletest should classify this as a build-pass compilation test; the header directives must be preserved because they set flags, revisions, target filters, auxiliary crates, or run mode.
