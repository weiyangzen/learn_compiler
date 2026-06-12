# Research: sources/rust-clippy/tests/workspace_test/module_style/pass_mod_with_dep_in_subdir/src/more/foo.rs

## Purpose
Child module file under `more`.

## Important APIs/Data Structures
Defines public struct `Foo`.

## Control Flow
Loaded through `more/mod.rs` and referenced from `main`.

## Dependencies
Depends on parent module declaration.

## Integration Points
Adds mixed module layout coverage within the main fixture.

## Risks
Renaming struct or module breaks path resolution.

## Test/Build Signals
Compiled by the module-style workspace test.
