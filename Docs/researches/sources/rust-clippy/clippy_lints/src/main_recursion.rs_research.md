# Research: sources/rust-clippy/clippy_lints/src/main_recursion.rs

## Purpose
Implements `MAIN_RECURSION`, a style lint that warns when code calls the crate entrypoint recursively, e.g. `main()`.

## Important APIs/Data Structures
`MainRecursion` stores one boolean, `has_no_std_attr`, computed in `check_crate`. It uses `is_no_std_crate` and `is_entrypoint_fn` from `clippy_utils`.

## Control Flow
`check_crate` records whether the crate is `no_std`. `check_expr_post` exits early for `no_std`, then detects zero-argument calls whose callee is a resolved path to an entrypoint function. Matching calls emit a help diagnostic suggesting a separate recursive helper.

## Dependencies
Relies on HIR `ExprKind::Call`, `QPath::Resolved`, resolved `DefId`s, and Clippy entrypoint/no-std utilities. Uses `snippet` for the callee name in the diagnostic.

## Integration Points
Registered as a late lint pass with crate-level and post-expression hooks. The lint is intentionally disabled for `no_std` crates because entrypoint patterns may be special.

## Risks
Only direct zero-argument path calls are recognized; calls through aliases, function pointers, or qualified wrappers are not linted. The no-std exemption trades missed warnings for lower false-positive risk.

## Test/Build Signals
Relevant tests should cover normal `fn main`, custom entrypoints if supported by `is_entrypoint_fn`, and no-std suppression. The file has no embedded tests.
