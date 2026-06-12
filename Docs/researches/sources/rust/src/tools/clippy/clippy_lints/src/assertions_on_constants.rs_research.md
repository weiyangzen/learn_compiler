# Research: sources/rust/src/tools/clippy/clippy_lints/src/assertions_on_constants.rs

## Purpose
This file implements `ASSERTIONS_ON_CONSTANTS`, warning on `assert!` and selected `debug_assert!` calls whose conditions are compile-time constants.

## Important APIs/Data Structures
`AssertionsOnConstants` stores `Msrv`. `as_bool_lit` extracts literal boolean values. The pass uses Clippy constant evaluation helpers to distinguish local constants and always-const contexts.

## Control Flow
`check_expr` finds root assert/debug_assert macro calls, extracts the condition, verifies it is const-evaluable, evaluates it to `Constant::Bool`, and decides whether the assertion is always true, always false, or should be moved into an explicit const context. It avoids warning for `debug_assert!(false)` and respects MSRV for const blocks or const panic suggestions.

## Dependencies
It depends on `clippy_config`, `clippy_utils::consts`, diagnostics, macro helpers, MSRV helpers, const-context utilities, rustc HIR/AST literal types, and macro diagnostic symbols.

## Integration Points
The lint runs as a late pass and integrates with macro expansion tracking and Clippy's const evaluator.

## Risks
Const evaluation and source locality are subtle; incorrectly warning in const contexts could change compile-time behavior. MSRV gates must stay aligned with language stabilization.

## Test/Build Signals
Tests should include literal booleans, const variables, debug assertions, const contexts, external constants, and MSRV-dependent suggestions.
