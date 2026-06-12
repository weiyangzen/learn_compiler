# Research: sources/rust/tests/ui/rust-2018/uniform-paths/cross-crate.rs
## Purpose
This listed file exercises Rust 2018 uniform path resolution and name ambiguity diagnostics for `cross-crate`. In compiletest terms, it anchors one or more compiler diagnostics.

## Important APIs/Data Structures
- fn `main`
- Attributes present: `#[built_in_attr]`, `#[tool_mod::skip]`.

## Control Flow
- Execution enters `main`, which is the primary runtime or diagnostic trigger for this UI test.

## Dependencies
- Imports: `cross_crate::*`.
- Extern crates: `cross_crate`.

## Integration Points
- Compiletest integration directives connect this file to auxiliary crates or special build modes: `aux-build:cross-crate.rs`.
- Edition selection is an integration point because the same syntax/name can change meaning across editions: `edition:2018`.

## Risks
- Edition-lint expectations are fragile around parser recovery, name-resolution suggestions, and machine-applicability classifications.
- Inline `//~` expectations make wording/span changes visible even when the semantic behavior is unchanged.

## Test/Build Signals
- Compiletest directives observed: `edition:2018`, `aux-build:cross-crate.rs`.
- Inline diagnostic expectation markers: 3.
- Crate/item attributes influencing the build: `#[built_in_attr]`, `#[tool_mod::skip]`.
- Source size: 12 line(s), 360 byte(s), from the listed file only.
