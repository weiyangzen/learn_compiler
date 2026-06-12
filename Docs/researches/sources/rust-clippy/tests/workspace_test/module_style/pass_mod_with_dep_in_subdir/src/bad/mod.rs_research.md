# Research: sources/rust-clippy/tests/workspace_test/module_style/pass_mod_with_dep_in_subdir/src/bad/mod.rs

## Purpose
Module file intentionally named with `mod.rs` in the main crate.

## Important APIs/Data Structures
Defines public struct `Thing`.

## Control Flow
Loaded by `mod bad;` in the main crate.

## Dependencies
Depends on Rust legacy module file discovery.

## Integration Points
This is the local crate surface for `self_named_module_files` testing.

## Risks
Because the main crate denies the lint, this layout would be risky if the lint applies here; the fixture is named pass because the chosen lint should allow it.

## Test/Build Signals
Integration test expects no failure.
