# Research: sources/rust/tests/ui/rust-2021/inherent-method-collision.rs
## Purpose
This listed file exercises Rust 2021 edition migration, prelude collision, keyword, panic, and reserved-prefix behavior for `inherent-method-collision`. Source comments summarize the scenario as: Test that we do NOT warn for inherent methods invoked via `T::` form.. In compiletest terms, it is expected to type-check/compile without diagnostics.

## Important APIs/Data Structures
- struct `MySeq`
- impl block
- fn `main`
- Attributes present: `#![deny(rust_2021_prelude_collisions)]`.

## Control Flow
- Execution enters `main`, which is the primary runtime or diagnostic trigger for this UI test.

## Dependencies
- No explicit imports or extern crates are visible; dependencies are primarily the language prelude, compiletest harness, and rustc diagnostics.

## Integration Points
- Integration is mainly through the UI test harness: rustc compiles the file and compares emitted diagnostics, output, or exit status with checked expectations.

## Risks
- Edition-lint expectations are fragile around parser recovery, name-resolution suggestions, and machine-applicability classifications.

## Test/Build Signals
- Compiletest directives observed: `check-pass`.
- Inline diagnostic expectation markers: 0.
- Crate/item attributes influencing the build: `#![deny(rust_2021_prelude_collisions)]`.
- Source size: 15 line(s), 273 byte(s), from the listed file only.
