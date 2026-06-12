# Research: sources/rust/tests/ui/rust-2018/uniform-paths/prelude-fail-2.rs
## Purpose
This listed file exercises Rust 2018 uniform path resolution and name ambiguity diagnostics for `prelude-fail-2`. Source comments summarize the scenario as: Built-in attribute. In compiletest terms, it anchors one or more compiler diagnostics.

## Important APIs/Data Structures
- fn `main`
- Attributes present: `#[imported_inline]`, `#[builtin::imported_inline]`, `#[imported_rustfmt::skip]`, `#[tool_mod::imported_rustfmt::skip]`.

## Control Flow
- Execution enters `main`, which is the primary runtime or diagnostic trigger for this UI test.

## Dependencies
- Imports: `inline as imported_inline`, `rustfmt as imported_rustfmt`.

## Integration Points
- Edition selection is an integration point because the same syntax/name can change meaning across editions: `edition:2018`.

## Risks
- Edition-lint expectations are fragile around parser recovery, name-resolution suggestions, and machine-applicability classifications.
- Inline `//~` expectations make wording/span changes visible even when the semantic behavior is unchanged.

## Test/Build Signals
- Compiletest directives observed: `edition:2018`.
- Inline diagnostic expectation markers: 6.
- Crate/item attributes influencing the build: `#[imported_inline]`, `#[builtin::imported_inline]`, `#[imported_rustfmt::skip]`, `#[tool_mod::imported_rustfmt::skip]`.
- Source size: 21 line(s), 752 byte(s), from the listed file only.
