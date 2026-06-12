# Research: sources/rust/tests/ui/rust-2018/edition-lint-inter-outlives/edition-lint-infer-outlives-multispan.rs
## Purpose
This listed file exercises Rust 2018 edition migration lints for inferred outlives requirements for `edition-lint-infer-outlives-multispan`. Source comments summarize the scenario as: These examples should live in edition-lint-infer-outlives.rs, but are split into this separate file because they can't be `rustfix`'d (and thus, can't be part of a `run-rustfix` test file) until rust-lang-nursery/rustfix#141. In compiletest terms, it anchors one or more compiler diagnostics.

## Important APIs/Data Structures
- fn `main`
- Attributes present: `#![allow(unused)]`, `#![deny(explicit_outlives_requirements)]`.

## Control Flow
- Execution enters `main`, which is the primary runtime or diagnostic trigger for this UI test.
- Macro expansion is part of the control path; name resolution or diagnostics may occur after expansion rather than directly at the written call site.

## Dependencies
- Imports: `std::fmt::Debug`.

## Integration Points
- Integration is mainly through the UI test harness: rustc compiles the file and compares emitted diagnostics, output, or exit status with checked expectations.

## Risks
- Edition-lint expectations are fragile around parser recovery, name-resolution suggestions, and machine-applicability classifications.
- Inline `//~` expectations make wording/span changes visible even when the semantic behavior is unchanged.

## Test/Build Signals
- No `//@` compiletest directives are present in this file.
- Inline diagnostic expectation markers: 72.
- Crate/item attributes influencing the build: `#![allow(unused)]`, `#![deny(explicit_outlives_requirements)]`.
- Source size: 388 line(s), 12864 byte(s), from the listed file only.
