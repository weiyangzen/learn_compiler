# Research: sources/rust/tests/ui/panic-handler/panic-handler-std.rs

## Purpose

`sources/rust/tests/ui/panic-handler/panic-handler-std.rs` is a Rust UI test for panic handler lang item validation in no_std/no_core contexts. As a compile-fail diagnostic test, `panic-handler-std.rs` preserves the compiler behavior exercised by its syntax, attributes, and expected diagnostics. The source evidence is notable tokens such as `panic_handler`, and `panic(`; inline expected diagnostics for ERROR; compiletest metadata.

## Important APIs/Data Structures

Named Rust items include functions: `panic`, and `main`.

Important attributes are `panic_handler`.

Imports include `core::panic::PanicInfo`.

External crate declarations include `core`.

Semantic focus terms are `panic_handler`, and `panic(`.

## Control Flow

Execution enters `main`, then exercises the declarations and expressions in the file in the order written. Expected diagnostics anchor the flow at annotated spans, including `found duplicate lang item `panic_impl``. The resulting compiletest mode is a compile-fail diagnostic test.

## Dependencies

This test depends on declared external crates `core`; standard or crate imports `core::panic::PanicInfo`; the panic runtime and libstd panic APIs.

## Integration Points

It integrates with lang-item collection, panic handler validation, no_std crate checking, and diagnostic tests for invalid handlers.

## Risks

Key risks are diagnostic wording or span drift can break the test even when the underlying compiler behavior is still correct; panic strategy metadata and lang-item rules are target-sensitive and can fail differently across crates or targets.

## Test/Build Signals

Compiletest directives include `normalize-stderr: "loaded from .*libstd-.*.rmeta" -> "loaded from SYSROOT/libstd-*.rmeta"`. Useful signals: compiletest should classify this as a compile-fail diagnostic test; the header directives must be preserved because they set flags, revisions, target filters, auxiliary crates, or run mode; 1 inline diagnostic annotation(s) should continue to match rustc output.
