# Research: sources/rust-clippy/clippy_lints/src/as_conversions.rs

## Purpose
This file implements `AS_CONVERSIONS`, a restriction lint that warns on every Rust `as` cast.

## Important APIs/data structures
The lint pass `AsConversions` is declared with `declare_lint_pass!`. It implements `LateLintPass::check_expr` and uses `ExprKind::Cast` as the trigger.

## Control flow
For each expression, `check_expr` matches `ExprKind::Cast`, skips external macros and proc-macro-originated code, then emits a diagnostic with help suggesting a safe wrapper.

## Dependencies
It depends on HIR expression kinds, `LateContext`, and Clippy proc-macro detection.

## Integration points
The lint is intentionally broad and complements more specific cast-related lints listed in its documentation.

## Risks
It does not inspect cast safety, so it is appropriate as a restriction lint rather than a correctness lint.

## Test/build signals
UI tests should verify any direct `as` conversion lints and macro/proc-macro exclusions do not.
