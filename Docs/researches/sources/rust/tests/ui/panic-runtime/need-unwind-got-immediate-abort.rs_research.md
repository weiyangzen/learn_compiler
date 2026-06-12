# Research: sources/rust/tests/ui/panic-runtime/need-unwind-got-immediate-abort.rs

## Purpose

`sources/rust/tests/ui/panic-runtime/need-unwind-got-immediate-abort.rs` is a Rust UI test for panic runtime crate selection, linking, and strategy compatibility. As a compile-fail diagnostic test, `need-unwind-got-immediate-abort.rs` preserves the compiler behavior exercised by its syntax, attributes, and expected diagnostics. The source evidence is notable tokens such as `abort`, `unwind`, `no_std`, `no_core`, `compile-flags`, and `aux-build`; inline expected diagnostics for ERROR; compiletest metadata.

## Important APIs/Data Structures

Named Rust items include functions: `main`.

Important attributes are `feature(no_core)`, `no_std`, `no_main`, `no_core`, and `no_mangle`.

External crate declarations include `minicore`, and `needs_unwind_immediate_abort`.

Semantic focus terms are `abort`, `unwind`, `no_std`, `no_core`, `compile-flags`, `aux-build`, `feature(`, `Option`, and `extern "C"`.

## Control Flow

Execution enters `main`, then exercises the declarations and expressions in the file in the order written. Expected diagnostics anchor the flow at annotated spans, including `the crate `needs_unwind_immediate_abort` was compiled with a panic strategy which is incompatible with `immediate-abort``. Compiletest first builds listed auxiliary crates, then compiles this file against those artifacts. The resulting compiletest mode is a compile-fail diagnostic test.

## Dependencies

This test depends on declared external crates `minicore`, and `needs_unwind_immediate_abort`; compiletest auxiliary builds `aux-build:needs-unwind-immediate-abort.rs`; harness configuration `aux-build:needs-unwind-immediate-abort.rs`, `compile-flags:-C panic=immediate-abort -Zunstable-options`, and `minicore-compile-flags: -Zunstable-options -Cpanic=immediate-abort`; core/lang-item availability instead of the full standard library; the panic runtime and libstd panic APIs.

## Integration Points

It integrates with panic strategy selection, panic runtime crates, crate metadata, and linker compatibility checks. Auxiliary crates named in the directives are part of the integration surface and must be built before the primary fixture.

## Risks

Key risks are diagnostic wording or span drift can break the test even when the underlying compiler behavior is still correct; panic strategy metadata and lang-item rules are target-sensitive and can fail differently across crates or targets; target filters in compiletest directives must stay aligned with platform support; unstable feature gates may be renamed, stabilized, or removed.

## Test/Build Signals

Compiletest directives include `build-fail`; `aux-build:needs-unwind-immediate-abort.rs`; `compile-flags:-C panic=immediate-abort -Zunstable-options`; `no-prefer-dynamic`; `add-minicore`; `minicore-compile-flags: -Zunstable-options -Cpanic=immediate-abort`. Useful signals: compiletest should classify this as a compile-fail diagnostic test; the header directives must be preserved because they set flags, revisions, target filters, auxiliary crates, or run mode; 1 inline diagnostic annotation(s) should continue to match rustc output.
