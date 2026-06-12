# Research: sources/rust/tests/ui/inline-const/instance-doesnt-depend-on-type.rs

## Purpose

`sources/rust/tests/ui/inline-const/instance-doesnt-depend-on-type.rs` is a passing UI test in the Rust compiler UI suite focused on inline const expression semantics. Its purpose is to lock down parser, resolver, type-checker, lint, or diagnostic behavior for the scenario named by `instance-doesnt-depend-on-type.rs`.

## Important APIs and Data Structures

- Functions and entry points include `main`.

## Control Flow

Compilation starts from the crate root and, for run-pass tests, `main` executes the constructed expressions or assertions after name resolution and type checking succeed.

## Dependencies

- It depends on `core` path resolution and lang/prelude availability.

## Integration Points

The report target integrates with Rust’s `tests/ui` compiletest harness as a passing UI test. Compiler subsystems touched include parsing/attribute handling, macro expansion when present, name resolution, type checking, lints, and diagnostic rendering.

## Risks

- Behavior is intentionally narrow: small edits can change the inline const expression semantics regression signal or invalidate expected diagnostics.
- Unsafe or intrinsic examples may compile while still depending on strict type-size, ABI, stability, or const-eval rules.

## Test and Build Signals

- Primary signal: compiletest should classify this as a passing UI test and compare any expected diagnostics/output for `sources/rust/tests/ui/inline-const/instance-doesnt-depend-on-type.rs`.
- A successful run/check/build without stderr drift is the expected outcome.
