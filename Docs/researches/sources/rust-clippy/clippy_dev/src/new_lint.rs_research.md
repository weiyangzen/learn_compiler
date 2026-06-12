# Research: sources/rust-clippy/clippy_dev/src/new_lint.rs

## Purpose
This file scaffolds new Clippy lints and tests. It can create standalone lint files or add a lint to an existing lint-type directory, optionally with MSRV-aware boilerplate.

## Important APIs/data structures
Public API `create` accepts version, pass, name, category, optional type directory, and MSRV flag. `Pass` is a `clap::ValueEnum`. Internal `LintData` carries scaffolding inputs, and `Context` adds IO context. Helpers include `create_lint`, `create_test`, `add_lint`, `get_lint_file_contents`, `create_lint_for_ty`, `setup_mod_file`, and `parse_mod_file`.

## Control flow
`create` normalizes cargo lints into the cargo type directory, creates implementation and test files, updates `clippy_lints/src/lib.rs` for root-level lints, and warns for early passes. Type-directory creation updates `mod.rs` with a declaration, lint-pass list entry, and `mod` item.

## Dependencies
It depends on `indoc`, parser cursor patterns, rustc lint pass naming conventions, Clippy config/MSRV types, and fixed test directories.

## Integration points
`main.rs` calls this for `new_lint`, then regenerates lint declarations through `parse_lint_decls().gen_decls`.

## Risks
The scaffolder assumes macro shapes in `mod.rs` and panics if they differ. It uses `create_new`, so existing files stop the operation.

## Test/build signals
Signals include newly created UI or cargo UI tests, successful `cargo dev update_lints`, and later `cargo uitest`/rustfmt runs.
