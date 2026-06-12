# Research: sources/rust-clippy/tests/workspace_test/module_style/pass_no_mod_with_dep_in_subdir/src/main.rs

## Purpose
Binary root for `pass-no-mod-with-dep-in-subdir`.

## Important APIs/Data Structures
Denies `clippy::mod_module_files`, declares `mod good`, reexports dependency `Thing`, and references local and dependency structs.

## Control Flow
Runtime is trivial; main forces module and dependency path resolution.

## Dependencies
Depends on local `good.rs` and dependency `dep_with_mod`.

## Integration Points
Core fixture ensuring dependency `mod.rs` files in subdirectories are ignored by primary package module-style lint.

## Risks
Changing denial or imports can obscure the regression being tested.

## Test/Build Signals
Expected to pass in `test_module_style_with_dep_in_subdir`.
