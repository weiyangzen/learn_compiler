# Research: sources/rust/tests/ui/rust-2018/async-ident-allowed.rs
## Purpose
This listed file exercises Rust 2018 edition migration, keyword, path, extern crate, and lint behavior for `async-ident-allowed`. Source comments summarize the scenario as: Don't make a suggestion for a raw identifier replacement unless raw identifiers are enabled.. In compiletest terms, it anchors one or more compiler diagnostics.

## Important APIs/Data Structures
- fn `main`
- Attributes present: `#![deny(rust_2018_compatibility)]`.

## Control Flow
- Execution enters `main`, which is the primary runtime or diagnostic trigger for this UI test.

## Dependencies
- No explicit imports or extern crates are visible; dependencies are primarily the language prelude, compiletest harness, and rustc diagnostics.

## Integration Points
- Edition selection is an integration point because the same syntax/name can change meaning across editions: `edition:2015`.

## Risks
- Edition-lint expectations are fragile around parser recovery, name-resolution suggestions, and machine-applicability classifications.
- Inline `//~` expectations make wording/span changes visible even when the semantic behavior is unchanged.

## Test/Build Signals
- Compiletest directives observed: `edition:2015`.
- Inline diagnostic expectation markers: 2.
- Crate/item attributes influencing the build: `#![deny(rust_2018_compatibility)]`.
- Source size: 11 line(s), 264 byte(s), from the listed file only.
