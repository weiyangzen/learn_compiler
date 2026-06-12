# Research: sources/rust/tests/ui/rust-2018/extern-crate-idiomatic-in-2018.rs
## Purpose
This listed file exercises Rust 2018 edition migration, keyword, path, extern crate, and lint behavior for `extern-crate-idiomatic-in-2018`. Source comments summarize the scenario as: The "normal case". Ideally we would remove the `extern crate` here, but we don't.. In compiletest terms, it anchors one or more compiler diagnostics.

## Important APIs/Data Structures
- fn `main`
- Attributes present: `#![deny(rust_2018_idioms)]`, `#![allow(dead_code)]`.

## Control Flow
- Execution enters `main`, which is the primary runtime or diagnostic trigger for this UI test.

## Dependencies
- Imports: `edition_lint_paths::foo`.
- Extern crates: `edition_lint_paths`, `edition_lint_paths as bar`.

## Integration Points
- Compiletest integration directives connect this file to auxiliary crates or special build modes: `aux-build:edition-lint-paths.rs`, `compile-flags:--extern edition_lint_paths`.
- Edition selection is an integration point because the same syntax/name can change meaning across editions: `aux-build:edition-lint-paths.rs`, `compile-flags:--extern edition_lint_paths`, `edition:2018`.
- Compiler flags or environment directives are part of the contract: `compile-flags:--extern edition_lint_paths`.

## Risks
- Edition-lint expectations are fragile around parser recovery, name-resolution suggestions, and machine-applicability classifications.
- Inline `//~` expectations make wording/span changes visible even when the semantic behavior is unchanged.

## Test/Build Signals
- Compiletest directives observed: `aux-build:edition-lint-paths.rs`, `run-rustfix`, `compile-flags:--extern edition_lint_paths`, `edition:2018`.
- Inline diagnostic expectation markers: 1.
- Crate/item attributes influencing the build: `#![deny(rust_2018_idioms)]`, `#![allow(dead_code)]`.
- Source size: 28 line(s), 762 byte(s), from the listed file only.
