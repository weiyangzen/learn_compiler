# Research: sources/rust/tests/ui/panic-handler/weak-lang-item.rs

## Purpose

`sources/rust/tests/ui/panic-handler/weak-lang-item.rs` is a Rust UI test for panic handler lang item validation in no_std/no_core contexts. As a compile-fail diagnostic test, `weak-lang-item.rs` preserves the compiler behavior exercised by its syntax, attributes, and expected diagnostics. The source evidence is notable tokens such as `panic_handler`, `unwind`, `no_std`, `lang_items`, `aux-build`, and `edition`; inline expected diagnostics for ERROR; compiletest metadata.

## Important APIs/Data Structures

Named Rust items include functions: `main`.

Important attributes are `no_std`, and `panic_handler`.

External crate declarations include `core`, and `weak_lang_items`.

Semantic focus terms are `panic_handler`, `unwind`, `no_std`, `lang_items`, `aux-build`, and `edition`.

## Control Flow

Execution enters `main`, then exercises the declarations and expressions in the file in the order written. Expected diagnostics anchor the flow at annotated spans, including `the name `core` is defined multiple times`, ``#[panic_handler]` function required, but not found`, and `unwinding panics are not supported without std`. Compiletest first builds listed auxiliary crates, then compiles this file against those artifacts. The resulting compiletest mode is a compile-fail diagnostic test.

## Dependencies

This test depends on declared external crates `core`, and `weak_lang_items`; compiletest auxiliary builds `aux-build:weak-lang-items.rs`; harness configuration `edition:2015`, `needs-unwind since it affects the error output`, and `ignore-emscripten missing eh_catch_typeinfo lang item`; core/lang-item availability instead of the full standard library; the panic runtime and libstd panic APIs.

## Integration Points

It integrates with lang-item collection, panic handler validation, no_std crate checking, and diagnostic tests for invalid handlers. Auxiliary crates named in the directives are part of the integration surface and must be built before the primary fixture.

## Risks

Key risks are diagnostic wording or span drift can break the test even when the underlying compiler behavior is still correct; panic strategy metadata and lang-item rules are target-sensitive and can fail differently across crates or targets; target filters in compiletest directives must stay aligned with platform support.

## Test/Build Signals

Compiletest directives include `edition:2015`; `aux-build:weak-lang-items.rs`; `needs-unwind since it affects the error output`; `ignore-emscripten missing eh_catch_typeinfo lang item`. Useful signals: compiletest should classify this as a compile-fail diagnostic test; the header directives must be preserved because they set flags, revisions, target filters, auxiliary crates, or run mode; 3 inline diagnostic annotation(s) should continue to match rustc output.
