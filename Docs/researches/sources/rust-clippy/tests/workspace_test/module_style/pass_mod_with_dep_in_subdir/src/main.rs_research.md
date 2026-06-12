# Research: sources/rust-clippy/tests/workspace_test/module_style/pass_mod_with_dep_in_subdir/src/main.rs

## Purpose
Binary root for `pass-mod-with-dep-in-subdir`.

## Important APIs/Data Structures
Denies `clippy::self_named_module_files`, declares `bad`, `more`, and external crate `dep_no_mod`, then references all exported structs.

## Control Flow
`main` only constructs zero-sized values through module paths to force resolution.

## Dependencies
Depends on local modules and the `dep-no-mod` path dependency.

## Integration Points
Core fixture proving module-style checks do not reject dependency modules in subdirectories.

## Risks
Module path or dependency import changes can make the test fail for reasons unrelated to the lint.

## Test/Build Signals
Selected by `test_module_style_with_dep_in_subdir` and expected to pass.
