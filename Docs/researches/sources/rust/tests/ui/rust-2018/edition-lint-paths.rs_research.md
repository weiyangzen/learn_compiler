# Research: sources/rust/tests/ui/rust-2018/edition-lint-paths.rs
## Purpose
This listed file exercises Rust 2018 edition migration, keyword, path, extern crate, and lint behavior for `edition-lint-paths`. In compiletest terms, it anchors one or more compiler diagnostics.

## Important APIs/Data Structures
- impl block
- fn `main`
- Attributes present: `#![deny(absolute_paths_not_starting_with_crate)]`, `#![allow(unused)]`.

## Control Flow
- Execution enters `main`, which is the primary runtime or diagnostic trigger for this UI test.

## Dependencies
- Imports: `edition_lint_paths`, `bar::Bar`, `super::bar::Bar2`, `crate::bar::Bar3`, `bar`, `crate::bar as something_else`, `{main, Bar as SomethingElse}`, `crate::{main as another_main, Bar as SomethingElse2}`, `edition_lint_paths as foo`, `*`, `edition_lint_paths as bar`.
- Extern crates: `edition_lint_paths`.

## Integration Points
- Compiletest integration directives connect this file to auxiliary crates or special build modes: `aux-build:edition-lint-paths.rs`.
- Edition selection is an integration point because the same syntax/name can change meaning across editions: `edition: 2015`, `aux-build:edition-lint-paths.rs`.

## Risks
- Edition-lint expectations are fragile around parser recovery, name-resolution suggestions, and machine-applicability classifications.
- Inline `//~` expectations make wording/span changes visible even when the semantic behavior is unchanged.

## Test/Build Signals
- Compiletest directives observed: `edition: 2015`, `aux-build:edition-lint-paths.rs`, `run-rustfix`.
- Inline diagnostic expectation markers: 18.
- Crate/item attributes influencing the build: `#![deny(absolute_paths_not_starting_with_crate)]`, `#![allow(unused)]`.
- Source size: 77 line(s), 1654 byte(s), from the listed file only.
