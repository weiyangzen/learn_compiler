# Research: sources/rust/tests/ui/rust-2018/edition-lint-uninferable-outlives.rs
## Purpose
This listed file exercises Rust 2018 edition migration, keyword, path, extern crate, and lint behavior for `edition-lint-uninferable-outlives`. Source comments summarize the scenario as: A case where we can't infer the outlives requirement. Example copied from RFC 2093. (https://rust-lang.github.io/rfcs/2093-infer-outlives.html. In compiletest terms, it is expected to type-check/compile without diagnostics.

## Important APIs/Data Structures
- trait `MakeRef`
- struct `Foo`
- fn `main`
- Attributes present: `#![allow(unused)]`, `#![deny(explicit_outlives_requirements)]`.

## Control Flow
- Execution enters `main`, which is the primary runtime or diagnostic trigger for this UI test.

## Dependencies
- No explicit imports or extern crates are visible; dependencies are primarily the language prelude, compiletest harness, and rustc diagnostics.

## Integration Points
- Integration is mainly through the UI test harness: rustc compiles the file and compares emitted diagnostics, output, or exit status with checked expectations.

## Risks
- Edition-lint expectations are fragile around parser recovery, name-resolution suggestions, and machine-applicability classifications.

## Test/Build Signals
- Compiletest directives observed: `build-pass (FIXME(62277): could be check-pass?)`.
- Inline diagnostic expectation markers: 0.
- Crate/item attributes influencing the build: `#![allow(unused)]`, `#![deny(explicit_outlives_requirements)]`.
- Source size: 30 line(s), 600 byte(s), from the listed file only.
