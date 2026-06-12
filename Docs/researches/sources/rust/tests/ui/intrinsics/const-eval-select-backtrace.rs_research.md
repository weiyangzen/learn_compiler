# Research: sources/rust/tests/ui/intrinsics/const-eval-select-backtrace.rs

## Purpose

`sources/rust/tests/ui/intrinsics/const-eval-select-backtrace.rs` is a UI test source or auxiliary crate in the Rust compiler UI suite focused on compiler intrinsic typing, stability, and codegen contracts. Its purpose is to lock down parser, resolver, type-checker, lint, or diagnostic behavior for the scenario named by `const-eval-select-backtrace.rs`.

## Important APIs and Data Structures

- Functions and entry points include `uhoh`, `c`, `main`.
- Constants/statics include `fn`.

## Control Flow

Compilation starts from the crate root and, for run-pass tests, `main` executes the constructed expressions or assertions after name resolution and type checking succeed.

## Dependencies

- It depends on standard library paths and prelude behavior.

## Integration Points

The report target integrates with Rust’s `tests/ui` compiletest harness as a UI test source or auxiliary crate. Expected diagnostics are maintained in sibling stderr files such as `sources/rust/tests/ui/intrinsics/const-eval-select-backtrace.run.stderr`, `sources/rust/tests/ui/intrinsics/const-eval-select-backtrace-std.run.stderr`. Compiler subsystems touched include parsing/attribute handling, macro expansion when present, name resolution, type checking, lints, and diagnostic rendering.

## Risks

- Behavior is intentionally narrow: small edits can change the compiler intrinsic typing, stability, and codegen contracts regression signal or invalidate expected diagnostics.
- Unsafe or intrinsic examples may compile while still depending on strict type-size, ABI, stability, or const-eval rules.

## Test and Build Signals

- Primary signal: compiletest should classify this as a UI test source or auxiliary crate and compare any expected diagnostics/output for `sources/rust/tests/ui/intrinsics/const-eval-select-backtrace.rs`.
