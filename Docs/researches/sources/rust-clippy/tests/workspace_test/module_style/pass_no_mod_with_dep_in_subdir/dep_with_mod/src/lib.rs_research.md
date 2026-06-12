# Research: sources/rust-clippy/tests/workspace_test/module_style/pass_no_mod_with_dep_in_subdir/dep_with_mod/src/lib.rs

## Purpose
Library root for `dep-with-mod`.

## Important APIs/Data Structures
Exports `with_mod` and function `foo` referencing `Thing`, `Inner`, and `Snarks` through nested modules.

## Control Flow
Compilation loads `with_mod/mod.rs`, `inner.rs`, `stuff.rs`, and `most.rs`.

## Dependencies
Depends on the nested module files.

## Integration Points
Dependency API is imported by the main fixture to prove dependency module style is not linted as primary code.

## Risks
Removing references may stop validating nested module resolution.

## Test/Build Signals
Expected to compile cleanly as a dependency.
