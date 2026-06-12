# Research: sources/rust/tests/ui/panic-handler/panic-handler-bad-signature-2.rs

## Purpose

`sources/rust/tests/ui/panic-handler/panic-handler-bad-signature-2.rs` is a Rust UI test for panic handler lang item validation in no_std/no_core contexts. As a compile-fail diagnostic test, `panic-handler-bad-signature-2.rs` preserves the compiler behavior exercised by its syntax, attributes, and expected diagnostics. The source evidence is notable tokens such as `panic_handler`, `panic(`, `abort`, `no_std`, and `compile-flags`; inline expected diagnostics for ERROR; compiletest metadata.

## Important APIs/Data Structures

Named Rust items include functions: `panic`; statics: `PanicInfo`.

Important attributes are `no_std`, `no_main`, and `panic_handler`.

Imports include `core::panic::PanicInfo`.

Semantic focus terms are `panic_handler`, `panic(`, `abort`, `no_std`, and `compile-flags`.

## Control Flow

rustc parses and type-checks the top-level item set, with helper functions such as `panic` supplying the interesting bodies. Expected diagnostics anchor the flow at annotated spans, including `#[panic_handler]` function has wrong type [E0308]`. The resulting compiletest mode is a compile-fail diagnostic test.

## Dependencies

This test depends on standard or crate imports `core::panic::PanicInfo`; harness configuration `compile-flags:-C panic=abort`; core/lang-item availability instead of the full standard library; the panic runtime and libstd panic APIs.

## Integration Points

It integrates with lang-item collection, panic handler validation, no_std crate checking, and diagnostic tests for invalid handlers.

## Risks

Key risks are diagnostic wording or span drift can break the test even when the underlying compiler behavior is still correct; panic strategy metadata and lang-item rules are target-sensitive and can fail differently across crates or targets.

## Test/Build Signals

Compiletest directives include `compile-flags:-C panic=abort`. Useful signals: compiletest should classify this as a compile-fail diagnostic test; the header directives must be preserved because they set flags, revisions, target filters, auxiliary crates, or run mode; 1 inline diagnostic annotation(s) should continue to match rustc output.
