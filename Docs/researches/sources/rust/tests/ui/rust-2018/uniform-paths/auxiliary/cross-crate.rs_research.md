# Research: sources/rust/tests/ui/rust-2018/uniform-paths/auxiliary/cross-crate.rs
## Purpose
This listed file exercises Rust 2018 uniform path resolution and name ambiguity diagnostics for `cross-crate`. In compiletest terms, it is an auxiliary crate or helper for sibling UI tests.

## Important APIs/Data Structures
- No named Rust API/data item is declared; the file is directive-driven or data-only.

## Control Flow
- The file has minimal executable structure; its value is in directives, attributes, or textual content consumed by the UI harness.

## Dependencies
- Imports: `ignore as built_in_attr`, `u8 as built_in_type`, `rustfmt as tool_mod`.

## Integration Points
- Edition selection is an integration point because the same syntax/name can change meaning across editions: `edition:2018`.
- As an auxiliary source, its public symbols/macros/attributes are intended to be consumed by sibling tests rather than validated alone.

## Risks
- Edition-lint expectations are fragile around parser recovery, name-resolution suggestions, and machine-applicability classifications.

## Test/Build Signals
- Compiletest directives observed: `edition:2018`.
- Inline diagnostic expectation markers: 0.
- Source size: 5 line(s), 109 byte(s), from the listed file only.
