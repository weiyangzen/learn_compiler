# Research: sources/rust-clippy/tests/workspace_test/module_style/pass_mod_with_dep_in_subdir/dep_no_mod/Cargo.toml

## Purpose
Manifest for dependency crate using no-`mod.rs` style inside the `pass_mod` fixture.

## Important APIs/Data Structures
Defines package `dep-no-mod` with no dependencies.

## Control Flow
Cargo builds it as a path dependency of `pass-mod-with-dep-in-subdir`.

## Dependencies
Depends only on Cargo and its local source tree.

## Integration Points
Serves as a dependency that should not be rejected by the parent crate module-style lint.

## Risks
Changing module layout may invalidate the fixture purpose.

## Test/Build Signals
Integration test expects the dependency to compile cleanly.
