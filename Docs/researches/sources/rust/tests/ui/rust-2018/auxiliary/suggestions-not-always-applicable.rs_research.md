# Research: sources/rust/tests/ui/rust-2018/auxiliary/suggestions-not-always-applicable.rs
## Purpose
This listed file exercises Rust 2018 edition migration, keyword, path, extern crate, and lint behavior for `suggestions-not-always-applicable`. In compiletest terms, it is an auxiliary crate or helper for sibling UI tests.

## Important APIs/Data Structures
- fn `foo`
- Attributes present: `#[proc_macro_attribute]`.

## Control Flow
- Procedural macro entry points or proc-macro-generated items participate in the tested behavior.

## Dependencies
- Imports: `proc_macro::*`.
- Extern crates: `proc_macro`.
- Notable library paths referenced: `proc_macro`.

## Integration Points
- Edition selection is an integration point because the same syntax/name can change meaning across editions: `edition:2015`.
- As an auxiliary source, its public symbols/macros/attributes are intended to be consumed by sibling tests rather than validated alone.

## Risks
- Edition-lint expectations are fragile around parser recovery, name-resolution suggestions, and machine-applicability classifications.

## Test/Build Signals
- Compiletest directives observed: `edition:2015`.
- Inline diagnostic expectation markers: 0.
- Crate/item attributes influencing the build: `#[proc_macro_attribute]`.
- Source size: 9 line(s), 209 byte(s), from the listed file only.
