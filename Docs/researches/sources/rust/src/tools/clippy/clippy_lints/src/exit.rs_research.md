# Research: sources/rust/src/tools/clippy/clippy_lints/src/exit.rs

## Purpose
Defines `EXIT`, a restriction lint that warns on `std::process::exit` calls outside a function named `main`.

## Important APIs/Data Structures
`Exit` is a `LateLintPass`. It matches HIR call expressions and resolves the callee against the `process_exit` diagnostic item.

## Control Flow
`check_expr` recognizes `process::exit(_)`, finds the containing owner item, verifies the owner is a function item, and lints when the function ident is not `main`. The implementation intentionally checks the enclosing function name instead of the crate entrypoint to avoid `--all-targets`/test-context false positives.

## Dependencies
Uses `clippy_utils::sym`, rustc HIR owner lookups, `qpath_res`, and late diagnostics.

## Integration Points
Runs on expressions and depends on rustc diagnostic item tagging for `std::process::exit`.

## Risks
Only direct resolved calls are detected. Functions named `main` in non-binary contexts are exempt by design, matching the stated policy but not necessarily actual entrypoint semantics.

## Test/Build Signals
Tests should include direct `std::process::exit`, imported `exit`, calls in `main`, helper functions, test builds, closures nested inside `main`, and macro-generated calls.
