# Research: sources/rust/tests/ui/intrinsics/invalid-ABI-rust-intrinsic.rs

## Purpose

`sources/rust/tests/ui/intrinsics/invalid-ABI-rust-intrinsic.rs` is a compile-fail UI test with inline diagnostics in the Rust compiler UI suite focused on compiler intrinsic typing, stability, and codegen contracts. Its purpose is to lock down parser, resolver, type-checker, lint, or diagnostic behavior for the scenario named by `invalid-ABI-rust-intrinsic.rs`.

## Important APIs and Data Structures

- Named types and traits: `Foo`.
- Impl blocks exercise receiver, trait, or coherence resolution for `Foo for ()`.
- Functions and entry points include `foo`, `hello`, `main`.

## Control Flow

Compilation starts from the crate root and, for run-pass tests, `main` executes the constructed expressions or assertions after name resolution and type checking succeed. The compile-fail path is anchored by 4 `ERROR` markers, which the UI harness compares against expected stderr output.

## Dependencies

- Dependencies are limited to rustc UI-test infrastructure and the Rust standard/prelude environment implied by the crate edition.

## Integration Points

The report target integrates with Rust’s `tests/ui` compiletest harness as a compile-fail UI test with inline diagnostics. Expected diagnostics are maintained in sibling stderr files such as `sources/rust/tests/ui/intrinsics/invalid-ABI-rust-intrinsic.stderr`. Compiler subsystems touched include parsing/attribute handling, macro expansion when present, name resolution, type checking, lints, and diagnostic rendering.

## Risks

- Behavior is intentionally narrow: small edits can change the compiler intrinsic typing, stability, and codegen contracts regression signal or invalidate expected diagnostics.
- Diagnostic wording, span labels, and suggestions are part of the contract and may require stderr updates when compiler messages intentionally change.
- Unsafe or intrinsic examples may compile while still depending on strict type-size, ABI, stability, or const-eval rules.

## Test and Build Signals

- Primary signal: compiletest should classify this as a compile-fail UI test with inline diagnostics and compare any expected diagnostics/output for `sources/rust/tests/ui/intrinsics/invalid-ABI-rust-intrinsic.rs`.
- Inline diagnostic density: 4 `ERROR` markers.
