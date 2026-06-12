# Research: sources/rust/tests/ui/rust-2018/edition-lint-inter-outlives/edition-lint-infer-outlives-macro.rs
## Purpose
This listed file exercises Rust 2018 edition migration lints for inferred outlives requirements for `edition-lint-infer-outlives-macro`. Source comments summarize the scenario as: Test that the lint does not fire if the predicate is from the local crate, but all the bounds are from an external macro.. In compiletest terms, it anchors one or more compiler diagnostics.

## Important APIs/Data Structures
- macro `make_foo`
- struct `Bar`
- struct `BarWhere`
- fn `main`
- Attributes present: `#![deny(explicit_outlives_requirements)]`, `#![allow(dead_code)]`, `#[macro_use]`.

## Control Flow
- Execution enters `main`, which is the primary runtime or diagnostic trigger for this UI test.
- Macro expansion is part of the control path; name resolution or diagnostics may occur after expansion rather than directly at the written call site.

## Dependencies
- Extern crates: `edition_lint_infer_outlives_macro`.

## Integration Points
- Compiletest integration directives connect this file to auxiliary crates or special build modes: `aux-build:edition-lint-infer-outlives-macro.rs`.
- Edition selection is an integration point because the same syntax/name can change meaning across editions: `edition:2018`, `aux-build:edition-lint-infer-outlives-macro.rs`.
- Target filters and needs directives constrain where the harness should run this test.

## Risks
- Edition-lint expectations are fragile around parser recovery, name-resolution suggestions, and machine-applicability classifications.
- Inline `//~` expectations make wording/span changes visible even when the semantic behavior is unchanged.

## Test/Build Signals
- Compiletest directives observed: `edition:2018`, `aux-build:edition-lint-infer-outlives-macro.rs`, `run-rustfix`, `ignore-parallel-frontend `note`s on different source lines`.
- Inline diagnostic expectation markers: 12.
- Crate/item attributes influencing the build: `#![deny(explicit_outlives_requirements)]`, `#![allow(dead_code)]`, `#[macro_use]`.
- Source size: 141 line(s), 4414 byte(s), from the listed file only.
