# Research: sources/rust/tests/ui/rust-2021/ice-unsized-fn-params-2.rs
## Purpose
This listed file exercises Rust 2021 edition migration, prelude collision, keyword, panic, and reserved-prefix behavior for `ice-unsized-fn-params-2`. Source comments summarize the scenario as: Test that it doesn't trigger an ICE when using an unsized fn params. https://github.com/rust-lang/rust/issues/120241. In compiletest terms, it anchors one or more compiler diagnostics.

## Important APIs/Data Structures
- fn `guard`
- fn `main`
- Attributes present: `#![feature(unsized_fn_params)]`.

## Control Flow
- Execution enters `main`, which is the primary runtime or diagnostic trigger for this UI test.
- The file deliberately reaches panic machinery; expected output or process status is part of the test surface.

## Dependencies
- No explicit imports or extern crates are visible; dependencies are primarily the language prelude, compiletest harness, and rustc diagnostics.

## Integration Points
- Edition selection is an integration point because the same syntax/name can change meaning across editions: `edition:2021`.

## Risks
- Edition-lint expectations are fragile around parser recovery, name-resolution suggestions, and machine-applicability classifications.
- Inline `//~` expectations make wording/span changes visible even when the semantic behavior is unchanged.

## Test/Build Signals
- Compiletest directives observed: `edition:2021`.
- Inline diagnostic expectation markers: 1.
- Crate/item attributes influencing the build: `#![feature(unsized_fn_params)]`.
- Source size: 12 line(s), 278 byte(s), from the listed file only.
