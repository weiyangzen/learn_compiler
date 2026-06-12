# Research: sources/uclibc-ng/libc/sysdeps/linux/sparc64/soft-fp/quad.h

## Purpose

`quad.h` defines IEEE quad-precision format parameters and maps generic soft-fp operations onto the limb width used by the target. On SPARC64 this describes the `long double`/TFmode ABI handled by the `_Qp_*` routines.

## Important APIs and Data Structures

The file defines `_FP_FRACBITS_Q as 113`, `exponent size 15`, `bias 16383`, `maximum exponent 32767`, `quiet-NaN and implicit-bit masks`, `and TFtype using GCC mode (TF). union _FP_UNION_Q exposes raw sign`, `exponent`, `and fraction fields. Public macros include FP_DECL_Q`, `unpack/pack variants`, `FP_ADD_Q`, `FP_SUB_Q`, `FP_MUL_Q`, `FP_DIV_Q`, `FP_SQRT_Q`, comparisons, and integer conversion helpers.

## Control Flow

Preprocessor branches choose four-limb quad support when `_FP_W_TYPE_SIZE < 64` and two-limb support otherwise. Each public macro delegates to raw limb operations and common semantic operations from `op-common.h`.

## Dependencies

The header depends on byte-order macros, `_FP_W_TYPE_SIZE`, format layout attributes, and the generic soft-fp operation headers. It assumes a compiler that supports TFmode.

## Integration Points

All `_Qp_*` source files include this header to declare quad temporaries and perform arithmetic, comparisons, conversions, and packing to pointer-based ABI results.

## Risks

Risks include endian bitfield layout mistakes, incorrect limb-count selection, TFmode ABI incompatibility, and NaN/implicit-bit mask errors that would affect every quad operation.

## Test and Build Signals

Signals include compiling all quad wrappers, ABI tests for 16-byte `long double` layout, raw pack/unpack round trips, NaN payload preservation, and arithmetic tests across normal, denormal, infinity, and zero classes.
