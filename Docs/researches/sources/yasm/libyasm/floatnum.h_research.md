# Research: sources/yasm/libyasm/floatnum.h

## Purpose

`floatnum.h` declares the opaque floating-point API used by libyasm to parse, copy, destroy, operate on, size-check, serialize, and debug-print floating constants.

## Important APIs/Data Structures

- The concrete `yasm_floatnum` layout is private to `floatnum.c`.
- Lifecycle APIs are `yasm_floatnum_initialize`, `yasm_floatnum_cleanup`, `yasm_floatnum_create`, `yasm_floatnum_copy`, and `yasm_floatnum_destroy`.
- Calculation API `yasm_floatnum_calc()` accepts a `yasm_expr_op`, though the implementation supports only a subset.
- Conversion APIs are `yasm_floatnum_get_int()` and `yasm_floatnum_get_sized()`.
- `yasm_floatnum_check_size()` validates currently supported bit widths.
- `yasm_floatnum_print()` is explicitly for debugging.

## Control Flow

Consumers initialize the subsystem before creating floatnums, create values from decimal strings, attach them to expression items, optionally apply expression operations, and serialize them into output buffers. Conversion status reports underflow as negative, overflow as positive, and success as zero.

## Dependencies

The header depends on `yasm_floatnum` and `yasm_expr_op` opaque/core declarations, `size_t`, `FILE`, and `YASM_LIB_DECL`. It does not expose BitVector implementation details.

## Integration Points

Expression handling owns floatnum copies and destruction through this interface. Data/object output code uses sized conversion for encoded constants. Diagnostic systems receive warnings/errors from the implementation when conversions or operations fail.

## Risks

- The API advertises a general expression operation parameter, but unsupported operations are runtime errors.
- Size-check support is limited to 16, 32, 64, and 80 bits in the implementation.
- `yasm_floatnum_get_sized()` has parameters for destination size, value size, shift, endianness, and warnings, but not all combinations are implemented.

## Test/Build Signals

Direct compile and behavior signals come from `floatnum_test.c` and any assembler tests that emit floating-point constants. Callers should verify initialization order and supported output sizes.
