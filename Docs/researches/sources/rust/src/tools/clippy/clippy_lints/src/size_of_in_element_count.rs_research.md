# Research: sources/rust/src/tools/clippy/clippy_lints/src/size_of_in_element_count.rs

## Purpose

Implements the correctness `SIZE_OF_IN_ELEMENT_COUNT` lint, warning when `size_of::<T>()` or `size_of_val::<T>()` is used where APIs expect a count of elements of `T`, not bytes.

## Important APIs/Data Structures

`get_size_of_ty` recursively searches count expressions through multiplication, division, and casts while tracking inverted division context. `get_pointee_ty_and_count_expr` recognizes pointer copy, slice-from-raw-parts, swap-nonoverlapping, and raw pointer offset/add/sub methods, returning the pointee type and count expression.

## Control Flow

`check_expr` asks for a recognized element-count call, skips byte pointees, extracts the type used in a `size_of` expression within the count argument, and lints when that type matches the pointee type.

## Dependencies

Depends on HIR calls and method calls, diagnostic item names for pointer and memory functions, raw pointer type inspection, binop kinds, typeck generic arguments, and Clippy diagnostic helpers.

## Integration Points

This is a late lint because it needs resolved diagnostic items and pointee types. It integrates with standard pointer APIs and raw pointer methods that take element counts.

## Risks

The recursive count search can miss aliases and helper functions, and division inversion is a heuristic. It intentionally skips `u8` because bytes and elements coincide. False positives are possible in expressions that multiply by size and later divide out indirectly.

## Test/Build Signals

Tests should cover `ptr::copy`, `copy_nonoverlapping`, raw pointer `add/offset`, slice creation, `u8` suppression, casts, multiplication and division forms, mismatched `size_of` types, and method versus free-function APIs.
