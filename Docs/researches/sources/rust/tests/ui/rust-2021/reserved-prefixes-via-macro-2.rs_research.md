# Research: sources/rust/tests/ui/rust-2021/reserved-prefixes-via-macro-2.rs
## Purpose
This listed file exercises Rust 2021 edition migration, prelude collision, keyword, panic, and reserved-prefix behavior for `reserved-prefixes-via-macro-2`. Source comments summarize the scenario as: Ok:. In compiletest terms, it anchors one or more compiler diagnostics.

## Important APIs/Data Structures
- fn `main`

## Control Flow
- Execution enters `main`, which is the primary runtime or diagnostic trigger for this UI test.
- Macro expansion is part of the control path; name resolution or diagnostics may occur after expansion rather than directly at the written call site.

## Dependencies
- Extern crates: `reserved_prefixes_macro_2018 as m2018`, `reserved_prefixes_macro_2021 as m2021`.

## Integration Points
- Edition selection is an integration point because the same syntax/name can change meaning across editions: `edition:2018`.

## Risks
- Edition-lint expectations are fragile around parser recovery, name-resolution suggestions, and machine-applicability classifications.
- Inline `//~` expectations make wording/span changes visible even when the semantic behavior is unchanged.

## Test/Build Signals
- Compiletest directives observed: `edition:2018`, `proc-macro: reserved-prefixes-macro-2018.rs`, `proc-macro: reserved-prefixes-macro-2021.rs`.
- Inline diagnostic expectation markers: 3.
- Source size: 21 line(s), 774 byte(s), from the listed file only.
