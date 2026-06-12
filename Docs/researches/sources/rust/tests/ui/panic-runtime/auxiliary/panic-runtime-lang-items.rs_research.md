# Research: sources/rust/tests/ui/panic-runtime/auxiliary/panic-runtime-lang-items.rs

## Purpose

`sources/rust/tests/ui/panic-runtime/auxiliary/panic-runtime-lang-items.rs` is a Rust UI test for panic runtime crate selection, linking, and strategy compatibility. As a default UI compile test, `panic-runtime-lang-items.rs` preserves the compiler behavior exercised by its syntax, attributes, and expected diagnostics. The source evidence is notable tokens such as `no_std`, `lang_items`, and `feature(`; compiletest metadata.

## Important APIs/Data Structures

Named Rust items include functions: `panic_impl`, and `eh_personality`; statics: `EH_CATCH_TYPEINFO`.

Important attributes are `crate_type = "rlib"`, `no_std`, `feature(lang_items)`, `lang = "panic_impl"`, `lang = "eh_personality"`, and `lang = "eh_catch_typeinfo"`.

Imports include `core::panic::PanicInfo`.

Semantic focus terms are `no_std`, `lang_items`, and `feature(`.

## Control Flow

rustc parses and type-checks the top-level item set, with helper functions such as `panic_impl`, and `eh_personality` supplying the interesting bodies. The resulting compiletest mode is a default UI compile test.

## Dependencies

This test depends on standard or crate imports `core::panic::PanicInfo`; core/lang-item availability instead of the full standard library.

## Integration Points

It integrates with panic strategy selection, panic runtime crates, crate metadata, and linker compatibility checks.

## Risks

Key risks are panic strategy metadata and lang-item rules are target-sensitive and can fail differently across crates or targets; unstable feature gates may be renamed, stabilized, or removed.

## Test/Build Signals

Compiletest directives include `no-prefer-dynamic`. Useful signals: compiletest should classify this as a default UI compile test; the header directives must be preserved because they set flags, revisions, target filters, auxiliary crates, or run mode.
