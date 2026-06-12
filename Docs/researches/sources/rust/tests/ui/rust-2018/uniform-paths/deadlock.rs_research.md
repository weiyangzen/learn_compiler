# Research: sources/rust/tests/ui/rust-2018/uniform-paths/deadlock.rs
## Purpose
This listed file exercises Rust 2018 uniform path resolution and name ambiguity diagnostics for `deadlock`. In compiletest terms, it anchors one or more compiler diagnostics.

## Important APIs/Data Structures
- fn `main`

## Control Flow
- Execution enters `main`, which is the primary runtime or diagnostic trigger for this UI test.

## Dependencies
- Imports: `bar::foo`, `foo::bar`.

## Integration Points
- Compiletest integration directives connect this file to auxiliary crates or special build modes: `compile-flags:--extern foo --extern bar`.
- Edition selection is an integration point because the same syntax/name can change meaning across editions: `edition:2018`.
- Compiler flags or environment directives are part of the contract: `compile-flags:--extern foo --extern bar`.

## Risks
- Edition-lint expectations are fragile around parser recovery, name-resolution suggestions, and machine-applicability classifications.
- Inline `//~` expectations make wording/span changes visible even when the semantic behavior is unchanged.

## Test/Build Signals
- Compiletest directives observed: `edition:2018`, `compile-flags:--extern foo --extern bar`.
- Inline diagnostic expectation markers: 1.
- Source size: 7 line(s), 141 byte(s), from the listed file only.
