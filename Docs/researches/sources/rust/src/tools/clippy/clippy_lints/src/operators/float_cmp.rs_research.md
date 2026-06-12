# Research: sources/rust/src/tools/clippy/clippy_lints/src/operators/float_cmp.rs

## Purpose

Warns on strict equality or inequality comparisons involving floating-point values or arrays, with a separate lint for constant floats.

## Important APIs/Data Structures

`check` filters `==` and `!=`. Helpers include `get_lint_and_message`, `is_allowed`, `is_signum`, `is_float`, and `is_array`.

## Control Flow

The lint constant-evaluates each side and allows zero or infinity constants. It ignores comparisons of two `signum()` results and functions whose name suggests equality logic. Depending on whether non-allowed constants are local, it emits FLOAT_CMP or FLOAT_CMP_CONST and suggests an error-margin comparison for non-array values.

## Dependencies

Depends on Clippy const evaluation with source locality, diagnostic suggestions, `Sugg`, parent item names, rustc type kinds, and float diagnostic symbols.

## Integration Points

Called by `Operators::check_expr` after binary dispatch. It shares expression type information with other operator lints but owns the float-specific exception list.

## Risks

Exact float equality can be intentional in some domains, so the lint has several escape hatches. Array comparisons are linted without a direct margin suggestion.

## Test/Build Signals

Signals include UI tests for zero/infinity allowances, constants vs locals, arrays, signum comparisons, equality implementation methods, and generated suggestions.
