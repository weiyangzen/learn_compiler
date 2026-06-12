# Research: sources/rust/tests/ui/rust-2024/unsafe-attributes/auxiliary/safe_attr.rs
## Purpose
This listed file exercises Rust 2024 unsafe attribute migration and diagnostics for `safe-attr`. In compiletest terms, it is an auxiliary crate or helper for sibling UI tests.

## Important APIs/Data Structures
- fn `safe`
- Attributes present: `#[proc_macro_attribute]`.

## Control Flow
- Procedural macro entry points or proc-macro-generated items participate in the tested behavior.

## Dependencies
- Imports: `proc_macro::TokenStream`.
- Extern crates: `proc_macro`.
- Notable library paths referenced: `proc_macro`.

## Integration Points
- As an auxiliary source, its public symbols/macros/attributes are intended to be consumed by sibling tests rather than validated alone.

## Risks
- Edition-lint expectations are fragile around parser recovery, name-resolution suggestions, and machine-applicability classifications.

## Test/Build Signals
- No `//@` compiletest directives are present in this file.
- Inline diagnostic expectation markers: 0.
- Crate/item attributes influencing the build: `#[proc_macro_attribute]`.
- Source size: 7 line(s), 158 byte(s), from the listed file only.
