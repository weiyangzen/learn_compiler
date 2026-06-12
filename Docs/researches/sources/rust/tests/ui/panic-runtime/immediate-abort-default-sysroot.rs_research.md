# Research: sources/rust/tests/ui/panic-runtime/immediate-abort-default-sysroot.rs

## Purpose

`sources/rust/tests/ui/panic-runtime/immediate-abort-default-sysroot.rs` is a Rust UI test for panic runtime crate selection, linking, and strategy compatibility. As a compile-fail diagnostic test, `immediate-abort-default-sysroot.rs` preserves the compiler behavior exercised by its syntax, attributes, and expected diagnostics. The source evidence is notable tokens such as `abort`, `unwind`, `test`, `compile-flags`, `aux-build`, and `Option`; inline expected diagnostics for ERROR; compiletest metadata.

## Important APIs/Data Structures

Named Rust items include functions: `main`.

External crate declarations include `needs_unwind`.

Semantic focus terms are `abort`, `unwind`, `test`, `compile-flags`, `aux-build`, and `Option`.

## Control Flow

Execution enters `main`, then exercises the declarations and expressions in the file in the order written. Expected diagnostics anchor the flow at annotated spans, including `the crate `core` was compiled with a panic strategy which is incompatible with `immediate-abort``. Compiletest first builds listed auxiliary crates, then compiles this file against those artifacts. The resulting compiletest mode is a compile-fail diagnostic test.

## Dependencies

This test depends on declared external crates `needs_unwind`; compiletest auxiliary builds `aux-build:needs-unwind.rs`; harness configuration `aux-build:needs-unwind.rs`, and `compile-flags:-C panic=immediate-abort -Zunstable-options`; the panic runtime and libstd panic APIs.

## Integration Points

It integrates with panic strategy selection, panic runtime crates, crate metadata, and linker compatibility checks. Auxiliary crates named in the directives are part of the integration surface and must be built before the primary fixture.

## Risks

Key risks are diagnostic wording or span drift can break the test even when the underlying compiler behavior is still correct; panic strategy metadata and lang-item rules are target-sensitive and can fail differently across crates or targets; target filters in compiletest directives must stay aligned with platform support.

## Test/Build Signals

Compiletest directives include `build-fail`; `aux-build:needs-unwind.rs`; `compile-flags:-C panic=immediate-abort -Zunstable-options`; `no-prefer-dynamic`. Useful signals: compiletest should classify this as a compile-fail diagnostic test; the header directives must be preserved because they set flags, revisions, target filters, auxiliary crates, or run mode; 1 inline diagnostic annotation(s) should continue to match rustc output.
