# Research: sources/rust/tests/ui/instrument-coverage/on-values.rs

## Purpose

`sources/rust/tests/ui/instrument-coverage/on-values.rs` is a passing UI test in the Rust compiler UI suite focused on coverage instrumentation flag validation. Its purpose is to lock down parser, resolver, type-checker, lint, or diagnostic behavior for the scenario named by `on-values.rs`.

## Important APIs and Data Structures

- Functions and entry points include `main`.

## Control Flow

Compilation starts from the crate root and, for run-pass tests, `main` executes the constructed expressions or assertions after name resolution and type checking succeed.

## Dependencies

- Compile flags affect the test: `compile-flags: -Zno-profiler-runtime`.

## Integration Points

The report target integrates with Rust’s `tests/ui` compiletest harness as a passing UI test. Compiler subsystems touched include parsing/attribute handling, macro expansion when present, name resolution, type checking, lints, and diagnostic rendering.

## Risks

- Behavior is intentionally narrow: small edits can change the coverage instrumentation flag validation regression signal or invalidate expected diagnostics.

## Test and Build Signals

- Primary signal: compiletest should classify this as a passing UI test and compare any expected diagnostics/output for `sources/rust/tests/ui/instrument-coverage/on-values.rs`.
- Revision matrix: `revisions: default y yes on true_ all`.
- Relevant compile flags: `compile-flags: -Zno-profiler-runtime`.
- A successful run/check/build without stderr drift is the expected outcome.
