# Research: sources/rust/tests/ui/rust-2018/local-path-suggestions-2015.rs
## Purpose
This listed file exercises Rust 2018 edition migration, keyword, path, extern crate, and lint behavior for `local-path-suggestions-2015`. Source comments summarize the scenario as: This test exists to demonstrate the behaviour of the import suggestions from the `local-path-suggestions-2018.rs` test when not using the 2018 edition.. In compiletest terms, it anchors one or more compiler diagnostics.

## Important APIs/Data Structures
- fn `main`

## Control Flow
- Execution enters `main`, which is the primary runtime or diagnostic trigger for this UI test.

## Dependencies
- Imports: `foo::Bar`, `foobar::Baz`.
- Extern crates: `baz as aux_baz`.

## Integration Points
- Compiletest integration directives connect this file to auxiliary crates or special build modes: `aux-build:baz.rs`, `compile-flags:--extern baz`.
- Edition selection is an integration point because the same syntax/name can change meaning across editions: `edition:2015`.
- Compiler flags or environment directives are part of the contract: `compile-flags:--extern baz`.

## Risks
- Edition-lint expectations are fragile around parser recovery, name-resolution suggestions, and machine-applicability classifications.
- Inline `//~` expectations make wording/span changes visible even when the semantic behavior is unchanged.

## Test/Build Signals
- Compiletest directives observed: `aux-build:baz.rs`, `compile-flags:--extern baz`, `edition:2015`.
- Inline diagnostic expectation markers: 1.
- Source size: 26 line(s), 458 byte(s), from the listed file only.
