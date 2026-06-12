# Research: sources/rust-clippy/tests/workspace_test/module_style/pass_no_mod_with_dep_in_subdir/Cargo.toml

## Purpose
Manifest for fixture denying `mod_module_files` while depending on a crate that uses `mod.rs`.

## Important APIs/Data Structures
Package `pass-no-mod-with-dep-in-subdir` depends on `dep-with-mod` path crate.

## Control Flow
Cargo builds it as a selected workspace member in the integration test.

## Dependencies
Depends on local dependency path.

## Integration Points
Pairs a no-`mod.rs` main crate with a `mod.rs` dependency to test dependency exclusion.

## Risks
Path/name drift breaks package selection.

## Test/Build Signals
Expected to pass under selected `cargo clippy` command.
