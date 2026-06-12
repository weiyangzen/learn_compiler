# Research: sources/rust/tests/ui/rust-2018/uniform-paths/macro-rules.rs
## Purpose
This listed file exercises Rust 2018 uniform path resolution and name ambiguity diagnostics for `macro-rules`. Source comments summarize the scenario as: Non-exported legacy macros are treated as `pub(crate)`.. In compiletest terms, it anchors one or more compiler diagnostics.

## Important APIs/Data Structures
- fn `main`
- Attributes present: `#![feature(decl_macro)]`, `#[allow(non_camel_case_types)]`, `#[macro_export]`.

## Control Flow
- Execution enters `main`, which is the primary runtime or diagnostic trigger for this UI test.
- Macro expansion is part of the control path; name resolution or diagnostics may occur after expansion rather than directly at the written call site.

## Dependencies
- Imports: `legacy_macro as _`.

## Integration Points
- Edition selection is an integration point because the same syntax/name can change meaning across editions: `edition:2018`.

## Risks
- Edition-lint expectations are fragile around parser recovery, name-resolution suggestions, and machine-applicability classifications.
- Inline `//~` expectations make wording/span changes visible even when the semantic behavior is unchanged.

## Test/Build Signals
- Compiletest directives observed: `edition:2018`.
- Inline diagnostic expectation markers: 1.
- Crate/item attributes influencing the build: `#![feature(decl_macro)]`, `#[allow(non_camel_case_types)]`, `#[macro_export]`.
- Source size: 42 line(s), 935 byte(s), from the listed file only.
