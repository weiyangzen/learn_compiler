# Research: sources/rust/tests/ui/panic-runtime/auxiliary/needs-immediate-abort.rs

## Purpose

`sources/rust/tests/ui/panic-runtime/auxiliary/needs-immediate-abort.rs` is a Rust UI test for panic runtime crate selection, linking, and strategy compatibility. As a default UI compile test, `needs-immediate-abort.rs` preserves the compiler behavior exercised by its syntax, attributes, and expected diagnostics. The source evidence is notable tokens such as `abort`, `no_std`, `no_core`, `compile-flags`, `feature(`, and `Option`; compiletest metadata.

## Important APIs/Data Structures

The file is primarily a syntax or diagnostic fixture with few durable named APIs; its important surface is the exact token stream presented to rustc.

Important attributes are `feature(no_core)`, `crate_type = "rlib"`, `no_std`, and `no_core`.

Semantic focus terms are `abort`, `no_std`, `no_core`, `compile-flags`, `feature(`, and `Option`.

## Control Flow

The control flow is mostly compile-time: rustc parses the fixture, expands any macros, applies attributes, and either accepts the source or emits the expected diagnostics. The resulting compiletest mode is a default UI compile test.

## Dependencies

This test depends on harness configuration `compile-flags:-C panic=immediate-abort -Zunstable-options`; core/lang-item availability instead of the full standard library; the panic runtime and libstd panic APIs.

## Integration Points

It integrates with panic strategy selection, panic runtime crates, crate metadata, and linker compatibility checks.

## Risks

Key risks are panic strategy metadata and lang-item rules are target-sensitive and can fail differently across crates or targets; unstable feature gates may be renamed, stabilized, or removed.

## Test/Build Signals

Compiletest directives include `compile-flags:-C panic=immediate-abort -Zunstable-options`; `no-prefer-dynamic`. Useful signals: compiletest should classify this as a default UI compile test; the header directives must be preserved because they set flags, revisions, target filters, auxiliary crates, or run mode.
