# Research: sources/rust-clippy/tests/workspace_test/module_style/pass_mod_with_dep_in_subdir/dep_no_mod/src/foo/hello.rs

## Purpose
Nested module in dependency crate `dep-no-mod`.

## Important APIs/Data Structures
Defines public struct `Hello`.

## Control Flow
Loaded through `pub mod hello` in `foo.rs`.

## Dependencies
Depends on Rust module path resolution.

## Integration Points
Referenced by the parent fixture main to ensure nested dependency modules are visible.

## Risks
Removing the struct breaks the downstream reference.

## Test/Build Signals
Build should pass during the module-style workspace test.
