# Research: sources/rust-clippy/tests/workspace_test/module_style/pass_mod_with_dep_in_subdir/src/more/inner/mod.rs

## Purpose
Nested legacy module file under `more`.

## Important APIs/Data Structures
Defines public struct `Inner`.

## Control Flow
Loaded by `pub mod inner` in `more/mod.rs` and referenced from `main`.

## Dependencies
Depends on Rust `mod.rs` discovery.

## Integration Points
Provides nested module-style coverage for the main fixture.

## Risks
Changing layout may alter lint coverage.

## Test/Build Signals
Expected to compile during workspace test.
