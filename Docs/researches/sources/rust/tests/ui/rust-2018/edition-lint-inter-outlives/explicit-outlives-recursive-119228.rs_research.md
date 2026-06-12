# Research: sources/rust/tests/ui/rust-2018/edition-lint-inter-outlives/explicit-outlives-recursive-119228.rs
## Purpose
This listed file exercises Rust 2018 edition migration lints for inferred outlives requirements for `explicit-outlives-recursive-119228`. Source comments summarize the scenario as: Simple recursive case: no warning. In compiletest terms, it is expected to type-check/compile without diagnostics.

## Important APIs/Data Structures
- trait `TypeCx`
- struct `Pat`
- struct `MyTypeContextSimpleRecursive`
- struct `MyTypeContextNotRecursive`
- struct `MyTypeContextMixedRecursive`
- fn `main`
- Attributes present: `#![deny(explicit_outlives_requirements)]`.

## Control Flow
- Execution enters `main`, which is the primary runtime or diagnostic trigger for this UI test.

## Dependencies
- No explicit imports or extern crates are visible; dependencies are primarily the language prelude, compiletest harness, and rustc diagnostics.

## Integration Points
- Integration is mainly through the UI test harness: rustc compiles the file and compares emitted diagnostics, output, or exit status with checked expectations.

## Risks
- Edition-lint expectations are fragile around parser recovery, name-resolution suggestions, and machine-applicability classifications.

## Test/Build Signals
- Compiletest directives observed: `run-rustfix`, `check-pass`.
- Inline diagnostic expectation markers: 0.
- Crate/item attributes influencing the build: `#![deny(explicit_outlives_requirements)]`.
- Source size: 41 line(s), 999 byte(s), from the listed file only.
