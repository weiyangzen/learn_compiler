# Research: sources/rust/tests/ui/rust-2018/extern-crate-rename.rs
## Purpose
This listed file exercises Rust 2018 edition migration, keyword, path, extern crate, and lint behavior for `extern-crate-rename`. Source comments summarize the scenario as: Oddball: crate is renamed, making it harder for us to rewrite paths. We don't (and we leave the `extern crate` in place).. In compiletest terms, it anchors one or more compiler diagnostics.

## Important APIs/Data Structures
- fn `main`
- Attributes present: `#![deny(absolute_paths_not_starting_with_crate)]`.

## Control Flow
- Execution enters `main`, which is the primary runtime or diagnostic trigger for this UI test.

## Dependencies
- Imports: `my_crate::foo`.
- Extern crates: `edition_lint_paths as my_crate`.

## Integration Points
- Compiletest integration directives connect this file to auxiliary crates or special build modes: `aux-build:edition-lint-paths.rs`.
- Edition selection is an integration point because the same syntax/name can change meaning across editions: `edition: 2015`, `aux-build:edition-lint-paths.rs`.

## Risks
- Edition-lint expectations are fragile around parser recovery, name-resolution suggestions, and machine-applicability classifications.
- Inline `//~` expectations make wording/span changes visible even when the semantic behavior is unchanged.

## Test/Build Signals
- Compiletest directives observed: `edition: 2015`, `aux-build:edition-lint-paths.rs`, `run-rustfix`.
- Inline diagnostic expectation markers: 2.
- Crate/item attributes influencing the build: `#![deny(absolute_paths_not_starting_with_crate)]`.
- Source size: 18 line(s), 431 byte(s), from the listed file only.
