# Research: sources/rust/tests/ui/rust-2024/unsafe-attributes/auxiliary/unsafe-attributes-pm.rs
## Purpose
This listed file exercises Rust 2024 unsafe attribute migration and diagnostics for `unsafe-attributes-pm`. In compiletest terms, it is an auxiliary crate or helper for sibling UI tests.

## Important APIs/Data Structures
- fn `missing_unsafe`
- fn `macro_rules_missing_unsafe`
- Attributes present: `#[proc_macro]`.

## Control Flow
- Macro expansion is part of the control path; name resolution or diagnostics may occur after expansion rather than directly at the written call site.
- Procedural macro entry points or proc-macro-generated items participate in the tested behavior.

## Dependencies
- Imports: `proc_macro::TokenStream`.
- Extern crates: `proc_macro`.
- Notable library paths referenced: `proc_macro`.

## Integration Points
- Edition selection is an integration point because the same syntax/name can change meaning across editions: `edition: 2018`.
- As an auxiliary source, its public symbols/macros/attributes are intended to be consumed by sibling tests rather than validated alone.

## Risks
- Edition-lint expectations are fragile around parser recovery, name-resolution suggestions, and machine-applicability classifications.

## Test/Build Signals
- Compiletest directives observed: `edition: 2018`.
- Inline diagnostic expectation markers: 0.
- Crate/item attributes influencing the build: `#[proc_macro]`.
- Source size: 19 line(s), 403 byte(s), from the listed file only.
