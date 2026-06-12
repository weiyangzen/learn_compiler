# Research: sources/rust/tests/ui/panic-runtime/want-abort-got-unwind2.rs

## Purpose

`sources/rust/tests/ui/panic-runtime/want-abort-got-unwind2.rs` is a Rust UI test for panic runtime crate selection, linking, and strategy compatibility. As a compile-fail diagnostic test, `want-abort-got-unwind2.rs` preserves the compiler behavior exercised by its syntax, attributes, and expected diagnostics. The source evidence is notable tokens such as `panic_runtime`, `abort`, `unwind`, `test`, `compile-flags`, and `aux-build`; inline expected diagnostics for ERROR; compiletest metadata.

## Important APIs/Data Structures

Named Rust items include functions: `main`.

External crate declarations include `wants_panic_runtime_unwind`.

Semantic focus terms are `panic_runtime`, `abort`, `unwind`, `test`, `compile-flags`, and `aux-build`.

## Control Flow

Execution enters `main`, then exercises the declarations and expressions in the file in the order written. Expected diagnostics anchor the flow at annotated spans, including `the linked panic runtime `panic_runtime_unwind` is not compiled with this crate's panic strategy `abort``. Compiletest first builds listed auxiliary crates, then compiles this file against those artifacts. The resulting compiletest mode is a compile-fail diagnostic test.

## Dependencies

This test depends on declared external crates `wants_panic_runtime_unwind`; compiletest auxiliary builds `aux-build:panic-runtime-unwind.rs`, and `aux-build:wants-panic-runtime-unwind.rs`; harness configuration `compile-flags:-C panic=abort`; the panic runtime and libstd panic APIs.

## Integration Points

It integrates with panic strategy selection, panic runtime crates, crate metadata, and linker compatibility checks. Auxiliary crates named in the directives are part of the integration surface and must be built before the primary fixture.

## Risks

Key risks are diagnostic wording or span drift can break the test even when the underlying compiler behavior is still correct; panic strategy metadata and lang-item rules are target-sensitive and can fail differently across crates or targets.

## Test/Build Signals

Compiletest directives include `build-fail`; `dont-check-compiler-stderr`; `aux-build:panic-runtime-unwind.rs`; `aux-build:wants-panic-runtime-unwind.rs`; `compile-flags:-C panic=abort`; `dont-require-annotations: ERROR`. Useful signals: compiletest should classify this as a compile-fail diagnostic test; the header directives must be preserved because they set flags, revisions, target filters, auxiliary crates, or run mode; 1 inline diagnostic annotation(s) should continue to match rustc output.
