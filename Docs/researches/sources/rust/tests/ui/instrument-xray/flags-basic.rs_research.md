# Research: sources/rust/tests/ui/instrument-xray/flags-basic.rs

## Purpose

`sources/rust/tests/ui/instrument-xray/flags-basic.rs` is a passing UI test in the Rust compiler UI suite focused on XRay instrumentation flag validation. Its purpose is to lock down parser, resolver, type-checker, lint, or diagnostic behavior for the scenario named by `flags-basic.rs`.

## Important APIs and Data Structures

- Functions and entry points include `main`.

## Control Flow

Compilation starts from the crate root and, for run-pass tests, `main` executes the constructed expressions or assertions after name resolution and type checking succeed.

## Dependencies

- Compile flags affect the test: `compile-flags: -Z instrument-xray`, `compile-flags: -Z instrument-xray=skip-exit`, `compile-flags: -Z instrument-xray=ignore-loops,instruction-threshold=300`.

## Integration Points

The report target integrates with Rust’s `tests/ui` compiletest harness as a passing UI test. Compiler subsystems touched include parsing/attribute handling, macro expansion when present, name resolution, type checking, lints, and diagnostic rendering.

## Risks

- Behavior is intentionally narrow: small edits can change the XRay instrumentation flag validation regression signal or invalidate expected diagnostics.

## Test and Build Signals

- Primary signal: compiletest should classify this as a passing UI test and compare any expected diagnostics/output for `sources/rust/tests/ui/instrument-xray/flags-basic.rs`.
- Relevant compile flags: `compile-flags: -Z instrument-xray`, `compile-flags: -Z instrument-xray=skip-exit`, `compile-flags: -Z instrument-xray=ignore-loops,instruction-threshold=300`.
- A successful run/check/build without stderr drift is the expected outcome.
