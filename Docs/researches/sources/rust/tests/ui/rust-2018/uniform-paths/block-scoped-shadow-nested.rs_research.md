# Research: sources/rust/tests/ui/rust-2018/uniform-paths/block-scoped-shadow-nested.rs
## Purpose
This listed file exercises Rust 2018 uniform path resolution and name ambiguity diagnostics for `block-scoped-shadow-nested`. In compiletest terms, it is expected to type-check/compile without diagnostics.

## Important APIs/Data Structures
- fn `foo`
- fn `main`

## Control Flow
- Execution enters `main`, which is the primary runtime or diagnostic trigger for this UI test.

## Dependencies
- Imports: `my::sub`, `sub::bar`.

## Integration Points
- Edition selection is an integration point because the same syntax/name can change meaning across editions: `edition:2018`.

## Risks
- Edition-lint expectations are fragile around parser recovery, name-resolution suggestions, and machine-applicability classifications.

## Test/Build Signals
- Compiletest directives observed: `check-pass`, `edition:2018`.
- Inline diagnostic expectation markers: 0.
- Source size: 21 line(s), 210 byte(s), from the listed file only.
