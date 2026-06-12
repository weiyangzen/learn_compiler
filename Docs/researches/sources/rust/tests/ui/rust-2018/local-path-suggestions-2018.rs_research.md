# Research: sources/rust/tests/ui/rust-2018/local-path-suggestions-2018.rs
## Purpose
This listed file exercises Rust 2018 edition migration, keyword, path, extern crate, and lint behavior for `local-path-suggestions-2018`. In compiletest terms, it anchors one or more compiler diagnostics.

## Important APIs/Data Structures
- fn `main`

## Control Flow
- Execution enters `main`, which is the primary runtime or diagnostic trigger for this UI test.

## Dependencies
- Imports: `foo::Bar`, `foobar::Baz`.

## Integration Points
- Compiletest integration directives connect this file to auxiliary crates or special build modes: `aux-build:baz.rs`, `compile-flags:--extern baz`.
- Edition selection is an integration point because the same syntax/name can change meaning across editions: `edition:2018`.
- Compiler flags or environment directives are part of the contract: `compile-flags:--extern baz`.

## Risks
- Edition-lint expectations are fragile around parser recovery, name-resolution suggestions, and machine-applicability classifications.
- Inline `//~` expectations make wording/span changes visible even when the semantic behavior is unchanged.

## Test/Build Signals
- Compiletest directives observed: `aux-build:baz.rs`, `compile-flags:--extern baz`, `edition:2018`.
- Inline diagnostic expectation markers: 2.
- Source size: 21 line(s), 304 byte(s), from the listed file only.
