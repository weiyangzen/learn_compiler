# Research: sources/rust/src/tools/clippy/clippy_lints/src/manual_slice_size_calculation.rs

## Purpose
Detects `slice.len() * size_of::<T>()` where the slice element type is `T`, and suggests `mem::size_of_val(slice)`.

## Important APIs/Data Structures
`MANUAL_SLICE_SIZE_CALCULATION` is implemented by `ManualSliceSizeCalculation { msrv }`. Helpers `simplify` and `simplify_half` match either operand order and return the slice receiver plus reference count.

## Control Flow
`check_expr` targets non-expanded multiplication. `simplify` peels initializer expressions and verifies one side is `[T].len()` while the other is `mem::size_of::<T>()`. The lint chooses either `&receiver` or dereferences based on how many references wrap the slice type, then emits `std::mem::size_of_val(...)` or `core::mem::size_of_val(...)`.

## Dependencies
Uses `expr_or_init`, `peel_and_count_ty_refs`, diagnostic item lookup for `mem_size_of`, `std_or_core`, const-context MSRV handling, and HIR method/call matching.

## Integration Points
The lint is a late expression pass. It adapts the path to `std` or `core` availability and gates const contexts on `CONST_SIZE_OF_VAL`.

## Risks
Reference-count handling is subtle because `size_of_val` expects a reference to an unsized value. The recognizer requires exact element type equality and ignores macro-expanded multiplication.

## Test/Build Signals
Tests should cover operand order, reference depths, `std` vs `core`, const contexts, mismatched element types, initializer aliases, macro expansions, and source snippets needing fallback.
