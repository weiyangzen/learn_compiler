# Research: sources/rust/tests/ui/rust-2018/unresolved-asterisk-imports.rs
## Purpose
This listed file exercises Rust 2018 edition migration, keyword, path, extern crate, and lint behavior for `unresolved-asterisk-imports`. In compiletest terms, it anchors one or more compiler diagnostics.

## Important APIs/Data Structures
- fn `main`

## Control Flow
- Execution enters `main`, which is the primary runtime or diagnostic trigger for this UI test.

## Dependencies
- Imports: `not_existing_crate::*`, `std as foo`.

## Integration Points
- Edition selection is an integration point because the same syntax/name can change meaning across editions: `edition:2018`.

## Risks
- Edition-lint expectations are fragile around parser recovery, name-resolution suggestions, and machine-applicability classifications.
- Inline `//~` expectations make wording/span changes visible even when the semantic behavior is unchanged.

## Test/Build Signals
- Compiletest directives observed: `edition:2018`.
- Inline diagnostic expectation markers: 1.
- Source size: 6 line(s), 123 byte(s), from the listed file only.
