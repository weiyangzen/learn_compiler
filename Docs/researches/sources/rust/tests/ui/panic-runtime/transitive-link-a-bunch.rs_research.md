# Research: sources/rust/tests/ui/panic-runtime/transitive-link-a-bunch.rs

## Purpose

`sources/rust/tests/ui/panic-runtime/transitive-link-a-bunch.rs` is a Rust UI test for panic runtime crate selection, linking, and strategy compatibility. As a compile-fail diagnostic test, `transitive-link-a-bunch.rs` preserves the compiler behavior exercised by its syntax, attributes, and expected diagnostics. The source evidence is notable tokens such as `panic_runtime`, `abort`, `unwind`, `no_std`, `lang_items`, and `aux-build`; inline expected diagnostics for ERROR; compiletest metadata.

## Important APIs/Data Structures

The file is primarily a syntax or diagnostic fixture with few durable named APIs; its important surface is the exact token stream presented to rustc.

Important attributes are `no_std`, and `no_main`.

External crate declarations include `wants_panic_runtime_unwind`, `wants_panic_runtime_abort`, and `panic_runtime_lang_items`.

Semantic focus terms are `panic_runtime`, `abort`, `unwind`, `no_std`, `lang_items`, and `aux-build`.

## Control Flow

The control flow is mostly compile-time: rustc parses the fixture, expands any macros, applies attributes, and either accepts the source or emits the expected diagnostics. Expected diagnostics anchor the flow at annotated spans, including `cannot link together two panic runtimes: panic_runtime_unwind and panic_runtime_abort`, `the linked panic runtime `panic_runtime_abort` is not compiled with this crate's panic strategy `unwind``, and `the crate `wants_panic_runtime_abort` requires panic strategy `abort` which is incompatible with this crate's strategy of `unwind``. Compiletest first builds listed auxiliary crates, then compiles this file against those artifacts. The resulting compiletest mode is a compile-fail diagnostic test.

## Dependencies

This test depends on declared external crates `wants_panic_runtime_unwind`, `wants_panic_runtime_abort`, and `panic_runtime_lang_items`; compiletest auxiliary builds `aux-build:panic-runtime-unwind.rs`, `aux-build:panic-runtime-abort.rs`, `aux-build:wants-panic-runtime-unwind.rs`, `aux-build:wants-panic-runtime-abort.rs`, and `aux-build:panic-runtime-lang-items.rs`; harness configuration `needs-unwind`; core/lang-item availability instead of the full standard library; the panic runtime and libstd panic APIs.

## Integration Points

It integrates with panic strategy selection, panic runtime crates, crate metadata, and linker compatibility checks. Auxiliary crates named in the directives are part of the integration surface and must be built before the primary fixture.

## Risks

Key risks are diagnostic wording or span drift can break the test even when the underlying compiler behavior is still correct; panic strategy metadata and lang-item rules are target-sensitive and can fail differently across crates or targets; target filters in compiletest directives must stay aligned with platform support.

## Test/Build Signals

Compiletest directives include `build-fail`; `needs-unwind`; `aux-build:panic-runtime-unwind.rs`; `aux-build:panic-runtime-abort.rs`; `aux-build:wants-panic-runtime-unwind.rs`; `aux-build:wants-panic-runtime-abort.rs`; `aux-build:panic-runtime-lang-items.rs`. Useful signals: compiletest should classify this as a compile-fail diagnostic test; the header directives must be preserved because they set flags, revisions, target filters, auxiliary crates, or run mode; 3 inline diagnostic annotation(s) should continue to match rustc output.
