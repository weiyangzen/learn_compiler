# Research: sources/rust/tests/ui/panic-runtime/auxiliary/panic-runtime-unwind2.rs

## Purpose

`sources/rust/tests/ui/panic-runtime/auxiliary/panic-runtime-unwind2.rs` is a Rust UI test for panic runtime crate selection, linking, and strategy compatibility. As a default UI compile test, `panic-runtime-unwind2.rs` preserves the compiler behavior exercised by its syntax, attributes, and expected diagnostics. The source evidence is notable tokens such as `panic_runtime`, `panic(`, `unwind`, `no_std`, `start`, and `compile-flags`; compiletest metadata.

## Important APIs/Data Structures

Named Rust items include functions: `__rust_maybe_catch_panic`, `__rust_start_panic`, and `rust_eh_personality`.

Important attributes are `feature(panic_runtime)`, `crate_type = "rlib"`, `no_std`, `panic_runtime`, and `no_mangle`.

Semantic focus terms are `panic_runtime`, `panic(`, `unwind`, `no_std`, `start`, `compile-flags`, `feature(`, and `extern "C"`.

## Control Flow

rustc parses and type-checks the top-level item set, with helper functions such as `__rust_maybe_catch_panic`, `__rust_start_panic`, and `rust_eh_personality` supplying the interesting bodies. The resulting compiletest mode is a default UI compile test.

## Dependencies

This test depends on harness configuration `compile-flags:-C panic=unwind`; core/lang-item availability instead of the full standard library; the panic runtime and libstd panic APIs.

## Integration Points

It integrates with panic strategy selection, panic runtime crates, crate metadata, and linker compatibility checks.

## Risks

Key risks are panic strategy metadata and lang-item rules are target-sensitive and can fail differently across crates or targets; unstable feature gates may be renamed, stabilized, or removed.

## Test/Build Signals

Compiletest directives include `compile-flags:-C panic=unwind`; `no-prefer-dynamic`. Useful signals: compiletest should classify this as a default UI compile test; the header directives must be preserved because they set flags, revisions, target filters, auxiliary crates, or run mode.
