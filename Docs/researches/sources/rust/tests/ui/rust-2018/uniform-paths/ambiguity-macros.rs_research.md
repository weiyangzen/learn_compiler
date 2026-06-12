# Research: sources/rust/tests/ui/rust-2018/uniform-paths/ambiguity-macros.rs
## Purpose
This listed file exercises Rust 2018 uniform path resolution and name ambiguity diagnostics for `ambiguity-macros`. Source comments summarize the scenario as: This test is similar to `ambiguity.rs`, but with macros defining local items.. In compiletest terms, it anchors one or more compiler diagnostics.

## Important APIs/Data Structures
- macro `m`
- fn `main`
- Attributes present: `#![allow(non_camel_case_types)]`.

## Control Flow
- Execution enters `main`, which is the primary runtime or diagnostic trigger for this UI test.
- Macro expansion is part of the control path; name resolution or diagnostics may occur after expansion rather than directly at the written call site.

## Dependencies
- Imports: `std::io`.
- Notable library paths referenced: `std::io`.

## Integration Points
- Edition selection is an integration point because the same syntax/name can change meaning across editions: `edition:2018`.

## Risks
- Edition-lint expectations are fragile around parser recovery, name-resolution suggestions, and machine-applicability classifications.
- Inline `//~` expectations make wording/span changes visible even when the semantic behavior is unchanged.

## Test/Build Signals
- Compiletest directives observed: `edition:2018`.
- Inline diagnostic expectation markers: 1.
- Crate/item attributes influencing the build: `#![allow(non_camel_case_types)]`.
- Source size: 19 line(s), 289 byte(s), from the listed file only.
