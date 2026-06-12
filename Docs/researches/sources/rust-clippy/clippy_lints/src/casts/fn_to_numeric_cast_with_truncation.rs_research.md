# Research: sources/rust-clippy/clippy_lints/src/casts/fn_to_numeric_cast_with_truncation.rs

## Purpose

`fn_to_numeric_cast_with_truncation.rs` implements `FN_TO_NUMERIC_CAST_WITH_TRUNCATION`, warning when a function address is cast to a numeric type narrower than a pointer.

## Important APIs/Data Structures

The entry point is `check(cx, expr, cast_from_expr, cast_from, cast_to)`. It uses type information to identify function-like source values and non-pointer-width integer targets.

## Control Flow

`check` emits on function-to-integer casts where the target can truncate the address representation. This is more specific than `FN_TO_NUMERIC_CAST_ANY` and more dangerous than pointer-sized casts.

## Dependencies

Dependencies include Clippy diagnostics, rustc HIR expressions, type APIs for functions and integers, and the parent lint constant.

## Integration Points

The casts dispatcher calls this after the broad and pointer-sized function cast checks in the numeric-target branch.

## Risks

Risks include architecture-dependent pointer sizes and intentional hashing/tagging of function addresses. The lint focuses on truncation risk rather than banning all function address casts.

## Test/Build Signals

Build signals are successful type-width access. Tests should cover function item to `u32` or `u16`, function pointer casts, pointer-sized integer targets, non-integer numeric targets, and target-pointer-width dependent cases.
