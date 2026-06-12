# Research: sources/rust/tests/ui/rust-2018/extern-crate-idiomatic.rs
## Purpose
This listed file exercises Rust 2018 edition migration, keyword, path, extern crate, and lint behavior for `extern-crate-idiomatic`. Source comments summarize the scenario as: The "normal case". Ideally we would remove the `extern crate` here, but we don't.. In compiletest terms, it is expected to compile and run successfully.

## Important APIs/Data Structures
- fn `main`
- Attributes present: `#![deny(absolute_paths_not_starting_with_crate)]`.

## Control Flow
- Execution enters `main`, which is the primary runtime or diagnostic trigger for this UI test.

## Dependencies
- Imports: `edition_lint_paths::foo`.
- Extern crates: `edition_lint_paths`.

## Integration Points
- Compiletest integration directives connect this file to auxiliary crates or special build modes: `aux-build:edition-lint-paths.rs`, `compile-flags:--extern edition_lint_paths`.
- Edition selection is an integration point because the same syntax/name can change meaning across editions: `aux-build:edition-lint-paths.rs`, `compile-flags:--extern edition_lint_paths`.
- Compiler flags or environment directives are part of the contract: `compile-flags:--extern edition_lint_paths`.

## Risks
- Edition-lint expectations are fragile around parser recovery, name-resolution suggestions, and machine-applicability classifications.

## Test/Build Signals
- Compiletest directives observed: `run-pass`, `aux-build:edition-lint-paths.rs`, `compile-flags:--extern edition_lint_paths`, `run-rustfix`.
- Inline diagnostic expectation markers: 0.
- Crate/item attributes influencing the build: `#![deny(absolute_paths_not_starting_with_crate)]`.
- Source size: 17 line(s), 340 byte(s), from the listed file only.
