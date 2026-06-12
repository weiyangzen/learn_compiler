# Research: sources/yasm/libyasm/bc-reserve.c

## Purpose

`bc-reserve.c` implements bytecodes for reserving uninitialized space, such as assembler reserve directives. It records an item count expression and item size, contributes size information to layout, and marks output as a gap instead of real bytes.

## Important APIs and Data Structures

- `bytecode_reserve` stores an owned `numitems` expression and an `itemsize` in bytes.
- `yasm_bc_create_reserve()` constructs the reserve bytecode.
- `yasm_bc_reserve_numitems()` identifies reserve bytecodes and returns their current item count expression plus item size.
- `bc_reserve_callback` marks the bytecode as `YASM_BC_SPECIAL_RESERVE`.
- `bc_reserve_finalize()` folds `numitems` into the generic bytecode `multiple` expression, multiplying it with any existing multiple.
- `bc_reserve_elem_size()` returns `itemsize` for symbol dereference sizing.

## Control Flow

Creation stores the count expression and item size. Finalization transfers ownership of `numitems` into `bc->multiple`, or multiplies it into an existing bytecode multiple, then clears the private pointer to avoid double free. Length calculation adds one item of `itemsize` to `bc->len`; the generic bytecode multiple then scales the total reserved size. Conversion to bytes is intentionally unreachable because `bytecode.c` special-cases `YASM_BC_SPECIAL_RESERVE` by returning a gap with size `bc->len * bc->mult_int`.

## Dependencies

The file depends on `coretype.h`, `errwarn.h`, `intnum.h`, `expr.h`, `value.h`, and `bytecode.h`. Expression support is needed for count multiplication and later multiple resolution by the generic bytecode engine.

## Integration Points

The implementation relies on `bytecode.c` to resolve and validate `bc->multiple`, including negative or non-constant counts. Section/object output code can treat `gap` output from `yasm_bc_tobytes()` as uninitialized space. Symbol handling can query element size through `yasm_bc_elem_size()` to interpret labels attached to reserved data.

## Risks

After finalization, `yasm_bc_reserve_numitems()` returns `NULL` because `numitems` has been moved into `bc->multiple`; callers must understand which lifecycle stage they are querying. Calling the private `tobytes` callback directly is an internal error. Very large item counts or item sizes can overflow `bc->len * bc->mult_int` in generic output sizing. Non-constant or negative reserve counts surface through the generic multiple logic, not through this file.

## Test and Build Signals

Existing signals include reserve-related assembler tests such as `reserve-err1.asm`, `reserve-err2.asm`, and `times-res.asm` in the libyasm tests directory. Additional coverage should verify gap output size, negative count diagnostics, element-size reporting, and interaction between reserve counts and an outer `TIMES` multiple.
