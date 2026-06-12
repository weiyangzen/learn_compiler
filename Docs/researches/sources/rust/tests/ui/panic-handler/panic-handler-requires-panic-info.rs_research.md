# Research: sources/rust/tests/ui/panic-handler/panic-handler-requires-panic-info.rs

## Purpose

`sources/rust/tests/ui/panic-handler/panic-handler-requires-panic-info.rs` is a Rust UI test for panic handler lang item validation in no_std/no_core contexts. As a compile-fail diagnostic test, `panic-handler-requires-panic-info.rs` preserves the compiler behavior exercised by its syntax, attributes, and expected diagnostics. The source evidence is notable tokens such as `panic_handler`, `panic(`, `abort`, `no_core`, `lang_items`, and `compile-flags`; inline expected diagnostics for ERROR; compiletest metadata.

## Important APIs/Data Structures

Named Rust items include functions: `panic`; traits: `PointeeSized`, `MetaSized`, and `Sized`.

Important attributes are `feature(lang_items)`, `feature(no_core)`, `no_core`, `no_main`, `panic_handler`, `lang = "pointee_sized"`, `lang = "meta_sized"`, and `lang = "sized"`.

Semantic focus terms are `panic_handler`, `panic(`, `abort`, `no_core`, `lang_items`, `compile-flags`, and `feature(`.

## Control Flow

rustc parses and type-checks the top-level item set, with helper functions such as `panic` supplying the interesting bodies. Expected diagnostics anchor the flow at annotated spans, including `requires `panic_info` lang_item`. The resulting compiletest mode is a compile-fail diagnostic test.

## Dependencies

This test depends on harness configuration `compile-flags:-C panic=abort`; core/lang-item availability instead of the full standard library; the panic runtime and libstd panic APIs.

## Integration Points

It integrates with lang-item collection, panic handler validation, no_std crate checking, and diagnostic tests for invalid handlers.

## Risks

Key risks are diagnostic wording or span drift can break the test even when the underlying compiler behavior is still correct; panic strategy metadata and lang-item rules are target-sensitive and can fail differently across crates or targets; unstable feature gates may be renamed, stabilized, or removed.

## Test/Build Signals

Compiletest directives include `compile-flags:-C panic=abort`. Useful signals: compiletest should classify this as a compile-fail diagnostic test; the header directives must be preserved because they set flags, revisions, target filters, auxiliary crates, or run mode; 1 inline diagnostic annotation(s) should continue to match rustc output.
