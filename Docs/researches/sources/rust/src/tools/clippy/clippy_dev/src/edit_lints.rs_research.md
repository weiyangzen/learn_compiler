# Research: sources/rust/src/tools/clippy/clippy_dev/src/edit_lints.rs

## Purpose

`edit_lints.rs` implements active lint lifecycle commands for deprecating, uplifting, and renaming Clippy lints. It updates parsed lint metadata, source declarations, module names, lint attributes, test files, and generated declarations.

## Important APIs and Data Structures

Public functions are `deprecate`, `uplift`, and `rename`. Important helpers include `remove_lint_declaration`, `update_rename_targets`, `create_ignored_prefixes`, test collection/rename/delete functions, `snake_to_pascal`, `uplift_update_fn`, and `rename_update_fn`. It uses `ParseCx`, `LintData`, `Lint`, `ActiveLint`, `DeprecatedLint`, `RenamedLint`, `LintName`, `FileUpdater`, and `Version`.

## Control Flow

Each command parses lint declarations, validates the target lint is active, mutates metadata, and uses `FileUpdater` to rewrite affected Rust files. Rename can rename the lint module file and test files, then token-scans Rust sources to update `clippy::old`, uppercase lint constants, PascalCase pass names, module references, and UI annotations. Uplift rewrites `clippy::old` references to rustc lint names and can remove module declarations.

## Dependencies

The module depends on dev parser cursor utilities, `rustc_lexer`, filesystem operations, OS string byte slicing/truncation, and utility functions for safe file updates and directory walking.

## Integration Points

`main.rs` dispatches `rename_lint`, `Deprecate`, and `Uplift` to this module. It feeds `data.gen_decls(UpdateMode::Change)` so generated lint lists, deprecated/renamed tests, and docs links stay consistent.

## Risks

Token-based rewrites are conservative but can miss nonstandard references or update unexpected matching identifiers. File and directory renames affect tests and modules; ignored prefixes avoid related lint-name collisions but require accurate parsed lint data.

## Test and Build Signals

Signals include successful dev commands on sample lints, clean `cargo dev update_lints --check` after edits, compiling Clippy after rename/deprecate/uplift, and UI test baselines updated by `cargo uibless` or equivalent.
