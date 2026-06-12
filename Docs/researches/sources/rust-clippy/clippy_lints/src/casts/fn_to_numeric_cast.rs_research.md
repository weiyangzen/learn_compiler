# Research: sources/rust-clippy/clippy_lints/src/casts/fn_to_numeric_cast.rs

## Purpose

`fn_to_numeric_cast.rs` implements `FN_TO_NUMERIC_CAST`, warning on function pointer or function item casts to integer types that are wide enough for a pointer but are not `usize`.

## Important APIs/Data Structures

The entry point is `check(cx, expr, cast_from_expr, cast_from, cast_to)`. It analyzes function-like source types and numeric target types.

## Control Flow

`check` first resolves the target integer bit width. If the source is function-like and the target width is at least the platform pointer width but the target type is not `usize`, it emits the lint and suggests casting to `usize` instead.

## Dependencies

Dependencies include Clippy diagnostics, rustc HIR expressions, rustc type APIs for function definitions/pointers and numeric types, and the parent lint constant.

## Integration Points

The casts dispatcher calls this in the numeric-target branch alongside the broader `fn_to_numeric_cast_any` and truncation-specific function cast lint.

## Risks

Risks include overlap with the other function-cast lints and target pointer-width differences. The target conditions keep this lint focused on address-sized integer casts that should spell their intent as `usize`.

## Test/Build Signals

Build signals are successful integration with `casts/mod.rs`. Tests should cover function item to `usize`, function pointer to `usize`, closure nonmatches, integer targets of other widths, and interaction with truncation-specific lints.
