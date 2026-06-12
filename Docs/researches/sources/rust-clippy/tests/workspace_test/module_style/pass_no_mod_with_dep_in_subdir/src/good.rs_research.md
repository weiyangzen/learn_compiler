# Research: sources/rust-clippy/tests/workspace_test/module_style/pass_no_mod_with_dep_in_subdir/src/good.rs

## Purpose
Main-crate module file using non-`mod.rs` style.

## Important APIs/Data Structures
Defines public struct `Thing`.

## Control Flow
Loaded by `mod good;` in the main crate.

## Dependencies
Depends on Rust module resolution.

## Integration Points
Represents compliant local module layout for `mod_module_files` denial.

## Risks
Renaming breaks main path use.

## Test/Build Signals
Compiled by the module-style test.
