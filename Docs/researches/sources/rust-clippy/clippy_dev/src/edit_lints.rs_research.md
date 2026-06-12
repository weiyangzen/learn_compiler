# Research: sources/rust-clippy/clippy_dev/src/edit_lints.rs

## Purpose
This file implements active lint lifecycle edits: deprecating, uplifting into rustc, and renaming Clippy lints. It updates lint metadata, source declarations, module references, and UI test files.

## Important APIs/data structures
Public APIs are `deprecate`, `uplift`, and `rename`. They operate on `LintData`, `Lint::{Active, Deprecated, Renamed}`, `ActiveLint`, `LintName`, and `FileUpdater`. Helper flows include `remove_lint_declaration`, `rename_test_files`, `delete_test_files`, `update_rename_targets`, `rename_update_fn`, and `uplift_update_fn`.

## Control flow
Each command parses declarations with `ParseCx::parse_lint_decls`. Deprecation replaces an active lint with `Lint::Deprecated`, deletes or edits its declaration, regenerates declarations, and prints follow-up guidance. Uplift records a rustc rename, removes the local lint, then token-rewrites `clippy::old` references to the rustc name. Rename records a Clippy rename, optionally renames the module file, renames tests, token-rewrites identifiers and comments, and regenerates declarations.

## Dependencies
It depends on the token cursor, parser ranges, `utils` filesystem helpers, `rustc_lexer::TokenKind`, and fixed directories such as `tests/ui` and `tests/ui-toml`.

## Integration points
The CLI dispatches here from `main.rs`; generated metadata comes from `generate.rs`; parser ranges come from `parse.rs`.

## Risks
Source rewriting is intentionally broad and token-based, so missed naming patterns or generated code can require manual inspection. Prefix-based test deletion/renaming needs ignored-prefix handling to avoid touching similarly named lints.

## Test/build signals
The command output instructs `cargo uitest` or `cargo uibless`. Reliable signals are regenerated lint files, renamed/deleted tests, and clean UI test output.
