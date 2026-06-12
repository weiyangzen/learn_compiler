# Research: sources/rust/tests/ui/rust-2018/edition-lint-inter-outlives/edition-lint-infer-outlives.rs
## Purpose
This listed file exercises Rust 2018 edition migration lints for inferred outlives requirements for `edition-lint-infer-outlives`. Source comments summarize the scenario as: Programmatically generated examples! Exercise outlives bounds for each of the following parameter/position combinations—. In compiletest terms, it anchors one or more compiler diagnostics.

## Important APIs/Data Structures
- struct `StaticRef`
- struct `TrailingCommaInWhereClause`
- struct `InferredWhereBoundWithInlineBound`
- fn `main`
- Attributes present: `#![allow(unused)]`, `#![deny(explicit_outlives_requirements)]`.

## Control Flow
- Execution enters `main`, which is the primary runtime or diagnostic trigger for this UI test.

## Dependencies
- Imports: `std::fmt::Debug`.

## Integration Points
- Integration is mainly through the UI test harness: rustc compiles the file and compares emitted diagnostics, output, or exit status with checked expectations.

## Risks
- Edition-lint expectations are fragile around parser recovery, name-resolution suggestions, and machine-applicability classifications.
- Inline `//~` expectations make wording/span changes visible even when the semantic behavior is unchanged.

## Test/Build Signals
- Compiletest directives observed: `run-rustfix`.
- Inline diagnostic expectation markers: 154.
- Crate/item attributes influencing the build: `#![allow(unused)]`, `#![deny(explicit_outlives_requirements)]`.
- Source size: 812 line(s), 24640 byte(s), from the listed file only.
