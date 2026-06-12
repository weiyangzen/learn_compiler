# Research: sources/rust/tests/ui/rust-2024/unsafe-attributes/unsafe-attributes-allow.rs
## Purpose
This listed file exercises Rust 2024 unsafe attribute migration and diagnostics for `unsafe-attributes-allow`. Source comments summarize the scenario as: Anti-regression test for https://github.com/rust-lang/rust/issues/140602 where the generated warning couldn't be allowed due too being attached to the wrong AST node.. In compiletest terms, it is expected to type-check/compile without diagnostics.

## Important APIs/Data Structures
- fn `main`
- Attributes present: `#![deny(unsafe_attr_outside_unsafe)]`, `#[allow(unsafe_attr_outside_unsafe)]`, `#[no_mangle]`.

## Control Flow
- Execution enters `main`, which is the primary runtime or diagnostic trigger for this UI test.

## Dependencies
- No explicit imports or extern crates are visible; dependencies are primarily the language prelude, compiletest harness, and rustc diagnostics.

## Integration Points
- Edition selection is an integration point because the same syntax/name can change meaning across editions: `edition: 2021`.

## Risks
- Edition-lint expectations are fragile around parser recovery, name-resolution suggestions, and machine-applicability classifications.

## Test/Build Signals
- Compiletest directives observed: `check-pass`, `edition: 2021`.
- Inline diagnostic expectation markers: 0.
- Crate/item attributes influencing the build: `#![deny(unsafe_attr_outside_unsafe)]`, `#[allow(unsafe_attr_outside_unsafe)]`, `#[no_mangle]`.
- Source size: 16 line(s), 364 byte(s), from the listed file only.
