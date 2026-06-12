# Research: sources/rust-clippy/tests/workspace_test/module_style/pass_mod_with_dep_in_subdir/Cargo.toml

## Purpose
Manifest for a module-style fixture that denies `self_named_module_files` in its main crate while depending on a subdirectory crate.

## Important APIs/Data Structures
`[package]` names `pass-mod-with-dep-in-subdir`; `[dependencies]` points to `dep-no-mod`.

## Control Flow
Cargo builds the main crate and dependency when selected by the workspace integration test.

## Dependencies
Depends on Cargo path dependency resolution.

## Integration Points
Paired with source files under `src/` and `dep_no_mod` to ensure module-style lints do not apply to dependencies.

## Risks
Renaming package or dependency path breaks `workspace.rs` package selection.

## Test/Build Signals
Expected to pass under `cargo clippy -p pass-mod-with-dep-in-subdir`.
