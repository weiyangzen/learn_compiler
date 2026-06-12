# Research: sources/rust/tests/ui/rust-2018/edition-lint-inter-outlives/auxiliary/edition-lint-infer-outlives-macro.rs
## Purpose
This listed file exercises Rust 2018 edition migration lints for inferred outlives requirements for `edition-lint-infer-outlives-macro`. In compiletest terms, it is an auxiliary crate or helper for sibling UI tests.

## Important APIs/Data Structures
- fn `foo`
- macro `gimme_a`
- Attributes present: `#[macro_export]`.

## Control Flow
- Macro expansion is part of the control path; name resolution or diagnostics may occur after expansion rather than directly at the written call site.

## Dependencies
- No explicit imports or extern crates are visible; dependencies are primarily the language prelude, compiletest harness, and rustc diagnostics.

## Integration Points
- As an auxiliary source, its public symbols/macros/attributes are intended to be consumed by sibling tests rather than validated alone.

## Risks
- Edition-lint expectations are fragile around parser recovery, name-resolution suggestions, and machine-applicability classifications.

## Test/Build Signals
- No `//@` compiletest directives are present in this file.
- Inline diagnostic expectation markers: 0.
- Crate/item attributes influencing the build: `#[macro_export]`.
- Source size: 6 line(s), 99 byte(s), from the listed file only.
