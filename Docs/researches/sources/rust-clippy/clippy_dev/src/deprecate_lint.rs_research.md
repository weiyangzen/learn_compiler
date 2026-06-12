# Research: sources/rust-clippy/clippy_dev/src/deprecate_lint.rs

## Purpose
This file implements older `deprecate` and `uplift` flows for Clippy lints. It finds an active lint, adds it to deprecated or renamed metadata, removes the lint declaration and related UI test assets, then regenerates lint metadata files.

## Important APIs/data structures
Key entry points are `deprecate`, `uplift`, and private `remove_lint_declaration`. It uses `ParseCx`, `Lint`, `DeprecatedLint`, `RenamedLint`, `Version`, `UpdateMode`, and `generate_lint_files`. File operations use `PathBuf`, `OsStr`, `fs`, and `io::Result`.

## Control flow
Both public functions query lint declarations and deprecated lint tables, build `clippy::name` strings in the arena, insert sorted metadata entries, resolve the module file path, remove the declaration, and call the generator on success. `remove_lint_declaration` either deletes a whole lint file when module and lint names match, or edits a shared module by removing the macro declaration, module line, and lint-pass list entry.

## Dependencies
The file depends on parser output, update-lint generation, and filesystem layout conventions under `clippy_lints/src` and `tests/ui`.

## Integration points
It integrates with generated lint metadata, deprecated/renamed lint lists, lint modules, and UI test assets.

## Risks
The implementation is string/range sensitive and contains panics for malformed source. It may leave manual cleanup in shared modules. In this code snapshot it is not exported by `lib.rs`, so it appears stale beside `edit_lints.rs`.

## Test/build signals
The code tells users to run `cargo uitest` after changes. Build signals include successful parser/generator execution and absence of panics while editing source files.
