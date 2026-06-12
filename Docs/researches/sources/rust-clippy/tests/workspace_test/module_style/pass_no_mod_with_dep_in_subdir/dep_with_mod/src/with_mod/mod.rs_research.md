# Research: sources/rust-clippy/tests/workspace_test/module_style/pass_no_mod_with_dep_in_subdir/dep_with_mod/src/with_mod/mod.rs

## Purpose
Legacy `mod.rs` module root for dependency `with_mod`.

## Important APIs/Data Structures
Exports `inner` and public struct `Thing`.

## Control Flow
Loaded by `pub mod with_mod` from dependency `lib.rs`.

## Dependencies
Depends on `with_mod/inner.rs`.

## Integration Points
Key dependency-side `mod.rs` file that should not be rejected by the main crate lint.

## Risks
Changing to non-`mod.rs` removes the regression case.

## Test/Build Signals
Integration test expects the overall package to pass.
