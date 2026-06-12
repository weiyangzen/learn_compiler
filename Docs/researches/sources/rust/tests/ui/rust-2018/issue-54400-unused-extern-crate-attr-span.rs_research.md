# Research: sources/rust/tests/ui/rust-2018/issue-54400-unused-extern-crate-attr-span.rs
## Purpose
This listed file exercises Rust 2018 edition migration, keyword, path, extern crate, and lint behavior for `issue-54400-unused-extern-crate-attr-span`. Source comments summarize the scenario as: The suggestion span should include the attribute.. In compiletest terms, it anchors one or more compiler diagnostics.

## Important APIs/Data Structures
- fn `main`
- Attributes present: `#![deny(rust_2018_idioms)]`, `#![allow(dead_code, unexpected_cfgs)]`, `#[cfg(not(FALSE))]`.

## Control Flow
- Execution enters `main`, which is the primary runtime or diagnostic trigger for this UI test.

## Dependencies
- Extern crates: `edition_lint_paths`.

## Integration Points
- Compiletest integration directives connect this file to auxiliary crates or special build modes: `aux-build:edition-lint-paths.rs`, `compile-flags:--extern edition_lint_paths`.
- Edition selection is an integration point because the same syntax/name can change meaning across editions: `aux-build:edition-lint-paths.rs`, `compile-flags:--extern edition_lint_paths`, `edition:2018`.
- Compiler flags or environment directives are part of the contract: `compile-flags:--extern edition_lint_paths`.

## Risks
- Edition-lint expectations are fragile around parser recovery, name-resolution suggestions, and machine-applicability classifications.
- Inline `//~` expectations make wording/span changes visible even when the semantic behavior is unchanged.

## Test/Build Signals
- Compiletest directives observed: `aux-build:edition-lint-paths.rs`, `run-rustfix`, `compile-flags:--extern edition_lint_paths`, `edition:2018`.
- Inline diagnostic expectation markers: 2.
- Crate/item attributes influencing the build: `#![deny(rust_2018_idioms)]`, `#![allow(dead_code, unexpected_cfgs)]`, `#[cfg(not(FALSE))]`.
- Platform/configuration tokens seen in source: `cfg(not(FALSE)`.
- Source size: 15 line(s), 349 byte(s), from the listed file only.
