# Research: sources/rust-clippy/clippy_lints/src/assertions_on_constants.rs

## Purpose
This file implements `ASSERTIONS_ON_CONSTANTS`, warning on `assert!` or `debug_assert!` conditions that evaluate to constants.

## Important APIs/data structures
`AssertionsOnConstants` stores `Msrv`. The pass uses `root_macro_call_first_node`, `find_assert_args`, `is_const_evaluatable`, `ConstEvalCtxt`, and helper `as_bool_lit`.

## Control flow
`check_expr` identifies assert/debug_assert macro calls, extracts the condition, verifies it is const-evaluatable, evaluates it with source information, accounts for const contexts and local constants, suppresses `debug_assert!(false)`, then emits help based on constant value and MSRV.

## Dependencies
It depends on macro utilities, constant evaluation helpers, MSRV gates for const blocks and const panic, and HIR expression context checks.

## Integration points
The late lint pass reports against macro-call spans and integrates with Clippy's constant evaluation utilities.

## Risks
Const evaluation source locality and context filtering are subtle; incorrect handling could lint legitimate compile-time assertions or miss optimized-out runtime assertions.

## Test/build signals
UI tests should cover true/false literals, const variables, debug assertions, const contexts, and MSRV-specific help.
