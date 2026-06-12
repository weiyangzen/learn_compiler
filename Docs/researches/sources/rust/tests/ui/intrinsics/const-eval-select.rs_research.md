# Research: sources/rust/tests/ui/intrinsics/const-eval-select.rs

## Purpose

`sources/rust/tests/ui/intrinsics/const-eval-select.rs` is a passing UI test in the Rust compiler UI suite focused on compiler intrinsic typing, stability, and codegen contracts. Its purpose is to lock down parser, resolver, type-checker, lint, or diagnostic behavior for the scenario named by `const-eval-select.rs`.

## Important APIs and Data Structures

- Import/re-export forms under test: `std::intrinsics::const_eval_select`.
- Functions and entry points include `yes`, `no`, `is_const_eval`, `main`.
- Constants/statics include `fn`, `YES`.

## Control Flow

Compilation starts from the crate root and, for run-pass tests, `main` executes the constructed expressions or assertions after name resolution and type checking succeed. Name resolution walks extern prelude entries, `extern crate` aliases, nested `use` trees, glob imports, and local module scopes before diagnostics or lint checks are emitted.

## Dependencies

- It depends on standard library paths and prelude behavior.

## Integration Points

The report target integrates with Rust’s `tests/ui` compiletest harness as a passing UI test. Expected diagnostics are maintained in sibling stderr files such as `sources/rust/tests/ui/intrinsics/const-eval-select-bad.stderr`, `sources/rust/tests/ui/intrinsics/const-eval-select-backtrace.run.stderr`, `sources/rust/tests/ui/intrinsics/const-eval-select-stability.stderr`, plus 1 more. Compiler subsystems touched include parsing/attribute handling, macro expansion when present, name resolution, type checking, lints, and diagnostic rendering.

## Risks

- Behavior is intentionally narrow: small edits can change the compiler intrinsic typing, stability, and codegen contracts regression signal or invalidate expected diagnostics.
- Import ordering, glob ambiguity, extern-prelude shadowing, and privacy are sensitive to resolver implementation details.
- Unsafe or intrinsic examples may compile while still depending on strict type-size, ABI, stability, or const-eval rules.

## Test and Build Signals

- Primary signal: compiletest should classify this as a passing UI test and compare any expected diagnostics/output for `sources/rust/tests/ui/intrinsics/const-eval-select.rs`.
- A successful run/check/build without stderr drift is the expected outcome.
