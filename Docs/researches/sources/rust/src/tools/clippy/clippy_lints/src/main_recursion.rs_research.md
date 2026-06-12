# Research: sources/rust/src/tools/clippy/clippy_lints/src/main_recursion.rs

## Purpose
This file implements `MAIN_RECURSION`, warning when code calls the program entrypoint recursively.

## Important APIs/Data Structures
`MainRecursion` stores a `has_no_std_attr` flag. The pass uses `is_no_std_crate` during `check_crate` and `is_entrypoint_fn` during expression checking.

## Control Flow
At crate start, it records whether the crate is `no_std`. For each expression after child traversal, it skips `no_std` crates, then matches zero-argument calls whose callee is a resolved path to the entrypoint function. Matching calls emit a help diagnostic suggesting another recursive helper function.

## Dependencies
It depends on HIR expression/path matching, entrypoint/no-std helpers from `clippy_utils`, snippets, and diagnostics.

## Integration Points
Standalone late lint pass declared in this file. It intentionally avoids `no_std` crates because special entrypoint setups may be legitimate.

## Risks
The check is narrow and may miss indirect calls or entrypoint aliases. It assumes ordinary hosted entrypoint semantics when `no_std` is absent.

## Test/Build Signals
Tests should include direct `main()`, calls from nested functions, non-entrypoint functions named `main` in modules, argument mismatch, and `#![no_std]` suppression.
