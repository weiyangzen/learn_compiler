# Research: sources/rust-clippy/tests/workspace_test/module_style/pass_mod_with_dep_in_subdir/dep_no_mod/src/foo.rs

## Purpose
Module file for dependency crate `dep-no-mod`.

## Important APIs/Data Structures
Declares `pub mod hello` and public struct `Thing`.

## Control Flow
`lib.rs` exposes this module; downstream main references both `Thing` and nested `hello`.

## Dependencies
Depends on sibling `foo/hello.rs`.

## Integration Points
Demonstrates no-`mod.rs` module style in a dependency ignored by the parent lint.

## Risks
Moving this to `foo/mod.rs` changes the fixture signal.

## Test/Build Signals
Compiled through the workspace module-style integration test.
