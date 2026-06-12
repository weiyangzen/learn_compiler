# Research: sources/rust/tests/ui/rust-2018/removing-extern-crate-malformed-cfg.rs
## Purpose
This listed file exercises Rust 2018 edition migration, keyword, path, extern crate, and lint behavior for `removing-extern-crate-malformed-cfg`. In compiletest terms, it anchors one or more compiler diagnostics.

## Important APIs/Data Structures
- fn `main`
- Attributes present: `#![warn(rust_2018_idioms)]`, `#[cfg_attr(test, "macro_use")]`, `#[cfg_attr(test)]`.

## Control Flow
- Execution enters `main`, which is the primary runtime or diagnostic trigger for this UI test.

## Dependencies
- Extern crates: `remove_extern_crate as foo`, `core`.

## Integration Points
- Compiletest integration directives connect this file to auxiliary crates or special build modes: `aux-build: remove-extern-crate.rs`.
- Edition selection is an integration point because the same syntax/name can change meaning across editions: `edition:2018`.
- Target filters and needs directives constrain where the harness should run this test.

## Risks
- Edition-lint expectations are fragile around parser recovery, name-resolution suggestions, and machine-applicability classifications.
- Inline `//~` expectations make wording/span changes visible even when the semantic behavior is unchanged.

## Test/Build Signals
- Compiletest directives observed: `edition:2018`, `aux-build: remove-extern-crate.rs`, `run-rustfix`, `rustfix-only-machine-applicable`.
- Inline diagnostic expectation markers: 6.
- Crate/item attributes influencing the build: `#![warn(rust_2018_idioms)]`, `#[cfg_attr(test, "macro_use")]`, `#[cfg_attr(test)]`.
- Platform/configuration tokens seen in source: `cfg_attr(test)`, `cfg_attr(test, "macro_use")`.
- Source size: 18 line(s), 514 byte(s), from the listed file only.
