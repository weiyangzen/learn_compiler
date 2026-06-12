# Research: sources/rust-clippy/tests/workspace_test/module_style/pass_no_mod_with_dep_in_subdir/dep_with_mod/Cargo.toml

## Purpose
Manifest for dependency crate using legacy `mod.rs` module files.

## Important APIs/Data Structures
Defines package `dep-with-mod` with no dependencies.

## Control Flow
Built as a path dependency of `pass-no-mod-with-dep-in-subdir`.

## Dependencies
Depends on its local source tree.

## Integration Points
Provides dependency-side module layout that should not trigger parent `mod_module_files` failure.

## Risks
Changing layout removes the regression coverage.

## Test/Build Signals
Compiled during module-style workspace integration test.
