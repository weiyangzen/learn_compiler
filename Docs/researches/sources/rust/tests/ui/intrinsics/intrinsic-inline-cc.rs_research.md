# Research: sources/rust/tests/ui/intrinsics/intrinsic-inline-cc.rs

## Purpose

`sources/rust/tests/ui/intrinsics/intrinsic-inline-cc.rs` is a passing UI test in the Rust compiler UI suite focused on compiler intrinsic typing, stability, and codegen contracts. Its purpose is to lock down parser, resolver, type-checker, lint, or diagnostic behavior for the scenario named by `intrinsic-inline-cc.rs`.

## Important APIs and Data Structures

- External crate entries: `cci_intrinsic`.
- Functions and entry points include `main`.

## Control Flow

Compilation starts from the crate root and, for run-pass tests, `main` executes the constructed expressions or assertions after name resolution and type checking succeed. Name resolution walks extern prelude entries, `extern crate` aliases, nested `use` trees, glob imports, and local module scopes before diagnostics or lint checks are emitted.

## Dependencies

- Auxiliary crates declared by directives: `aux-build:cci_intrinsic.rs`.
- The source names external crates or built-in crates such as `cci_intrinsic`.

## Integration Points

The report target integrates with Rust’s `tests/ui` compiletest harness as a passing UI test. The crate builds against auxiliary test crates before the primary compile step. Compiler subsystems touched include parsing/attribute handling, macro expansion when present, name resolution, type checking, lints, and diagnostic rendering.

## Risks

- Behavior is intentionally narrow: small edits can change the compiler intrinsic typing, stability, and codegen contracts regression signal or invalidate expected diagnostics.
- Unsafe or intrinsic examples may compile while still depending on strict type-size, ABI, stability, or const-eval rules.

## Test and Build Signals

- Primary signal: compiletest should classify this as a passing UI test and compare any expected diagnostics/output for `sources/rust/tests/ui/intrinsics/intrinsic-inline-cc.rs`.
- Auxiliary build prerequisites: `aux-build:cci_intrinsic.rs`.
- A successful run/check/build without stderr drift is the expected outcome.
