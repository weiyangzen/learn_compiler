# Research: sources/rust/tests/ui/intrinsics/always-gets-overridden.rs

## Purpose

`sources/rust/tests/ui/intrinsics/always-gets-overridden.rs` is a passing UI test in the Rust compiler UI suite focused on compiler intrinsic typing, stability, and codegen contracts. Its purpose is to lock down parser, resolver, type-checker, lint, or diagnostic behavior for the scenario named by `always-gets-overridden.rs`.

## Important APIs and Data Structures

- Named types and traits: `Trait`.
- Impl blocks exercise receiver, trait, or coherence resolution for `Trait for ()`.
- Functions and entry points include `vtable_size`, `main`.

## Control Flow

Compilation starts from the crate root and, for run-pass tests, `main` executes the constructed expressions or assertions after name resolution and type checking succeed.

## Dependencies

- It depends on `core` path resolution and lang/prelude availability.

## Integration Points

The report target integrates with Rust’s `tests/ui` compiletest harness as a passing UI test. Compiler subsystems touched include parsing/attribute handling, macro expansion when present, name resolution, type checking, lints, and diagnostic rendering.

## Risks

- Behavior is intentionally narrow: small edits can change the compiler intrinsic typing, stability, and codegen contracts regression signal or invalidate expected diagnostics.
- Unsafe or intrinsic examples may compile while still depending on strict type-size, ABI, stability, or const-eval rules.

## Test and Build Signals

- Primary signal: compiletest should classify this as a passing UI test and compare any expected diagnostics/output for `sources/rust/tests/ui/intrinsics/always-gets-overridden.rs`.
- A successful run/check/build without stderr drift is the expected outcome.
