# Research: sources/rust-clippy/tests/workspace_test/module_style/pass_mod_with_dep_in_subdir/dep_no_mod/src/lib.rs

## Purpose
Library root for dependency crate `dep-no-mod`.

## Important APIs/Data Structures
Exports `pub mod foo` and function `foo` that references `foo::Thing`.

## Control Flow
Compilation loads `foo.rs`, which then loads `foo/hello.rs`.

## Dependencies
Depends on local module files.

## Integration Points
Provides dependency API used by `pass-mod-with-dep-in-subdir`.

## Risks
Changing module style may alter which Clippy module lint would fire if dependencies were linted.

## Test/Build Signals
Expected to compile cleanly as a dependency.
