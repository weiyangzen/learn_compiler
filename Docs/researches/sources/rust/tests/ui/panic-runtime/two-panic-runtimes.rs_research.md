# Research: sources/rust/tests/ui/panic-runtime/two-panic-runtimes.rs

## Purpose

`sources/rust/tests/ui/panic-runtime/two-panic-runtimes.rs` is a Rust UI test for panic runtime crate selection, linking, and strategy compatibility. As a compile-fail diagnostic test, `two-panic-runtimes.rs` preserves the compiler behavior exercised by its syntax, attributes, and expected diagnostics. The source evidence is notable tokens such as `panic_runtime`, `abort`, `unwind`, `no_std`, `lang_items`, and `test`; inline expected diagnostics for ERROR; compiletest metadata.

## Important APIs/Data Structures

Named Rust items include functions: `main`.

Important attributes are `no_std`, and `no_main`.

External crate declarations include `panic_runtime_unwind`, `panic_runtime_unwind2`, and `panic_runtime_lang_items`.

Semantic focus terms are `panic_runtime`, `abort`, `unwind`, `no_std`, `lang_items`, `test`, and `aux-build`.

## Control Flow

Execution enters `main`, then exercises the declarations and expressions in the file in the order written. Expected diagnostics anchor the flow at annotated spans, including `cannot link together two panic runtimes: panic_runtime_unwind and panic_runtime_unwind2`. Compiletest first builds listed auxiliary crates, then compiles this file against those artifacts. The resulting compiletest mode is a compile-fail diagnostic test.

## Dependencies

This test depends on declared external crates `panic_runtime_unwind`, `panic_runtime_unwind2`, and `panic_runtime_lang_items`; compiletest auxiliary builds `aux-build:panic-runtime-unwind.rs`, `aux-build:panic-runtime-unwind2.rs`, and `aux-build:panic-runtime-lang-items.rs`; core/lang-item availability instead of the full standard library; the panic runtime and libstd panic APIs.

## Integration Points

It integrates with panic strategy selection, panic runtime crates, crate metadata, and linker compatibility checks. Auxiliary crates named in the directives are part of the integration surface and must be built before the primary fixture.

## Risks

Key risks are diagnostic wording or span drift can break the test even when the underlying compiler behavior is still correct; panic strategy metadata and lang-item rules are target-sensitive and can fail differently across crates or targets.

## Test/Build Signals

Compiletest directives include `build-fail`; `dont-check-compiler-stderr`; `aux-build:panic-runtime-unwind.rs`; `aux-build:panic-runtime-unwind2.rs`; `aux-build:panic-runtime-lang-items.rs`; `dont-require-annotations: ERROR`. Useful signals: compiletest should classify this as a compile-fail diagnostic test; the header directives must be preserved because they set flags, revisions, target filters, auxiliary crates, or run mode; 1 inline diagnostic annotation(s) should continue to match rustc output.
