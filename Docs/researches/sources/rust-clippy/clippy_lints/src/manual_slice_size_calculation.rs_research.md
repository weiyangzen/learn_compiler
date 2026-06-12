# Research: sources/rust-clippy/clippy_lints/src/manual_slice_size_calculation.rs

## Purpose
Implements `MANUAL_SLICE_SIZE_CALCULATION`, replacing `slice.len() * size_of::<T>()` with `mem::size_of_val(slice)`.

## Important APIs/Data Structures
`ManualSliceSizeCalculation` stores MSRV. `simplify` and `simplify_half` identify the `len()` side and the `size_of::<T>()` side, returning the slice receiver and reference count.

## Control Flow
`check_expr` matches non-expanded multiplication and calls `simplify` for either operand order. It verifies the receiver is a slice whose element type matches the `size_of` type and respects const-context MSRV for `size_of_val`. It chooses `&` or dereference prefixes based on the receiver reference count and emits `std_or_core::mem::size_of_val(...)`.

## Dependencies
Uses `expr_or_init`, HIR method/call/path matching, diagnostic item `mem_size_of`, type peeling/counting references, `std_or_core`, and MSRV.

## Integration Points
Standalone late lint over expressions. It integrates with crate std/core availability to produce the correct path prefix.

## Risks
Reference-prefix generation is subtle for receivers with multiple references. The lint only handles direct `len()` and `size_of` multiplication forms.

## Test/Build Signals
Tests should cover operand order, initialized temporaries, reference depths, core-only crates, const contexts, mismatched element types, and macro expansion.
