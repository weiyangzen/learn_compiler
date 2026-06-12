# Research: sources/uclibc-ng/libc/sysdeps/linux/sparc64/soft-fp/double.h

## Purpose
Defines the soft-fp double-precision format macros, packing/unpacking helpers, and operation templates for SPARC64 software floating point.

## Important APIs/Data Structures
Key macros/constants: `SOFT_FP_DOUBLE_H=1`, `_FP_FRACTBITS_D=(2 * _FP_W_TYPE_SIZE)`, `_FP_FRACTBITS_DW_D=(4 * _FP_W_TYPE_SIZE)`, `_FP_FRACTBITS_D=_FP_W_TYPE_SIZE`, `_FP_FRACTBITS_DW_D=(2 * _FP_W_TYPE_SIZE)`, `_FP_FRACBITS_D=53`, `_FP_FRACXBITS_D=(_FP_FRACTBITS_D - _FP_FRACB`, `_FP_WFRACBITS_D=(_FP_WORKBITS + _FP_FRACBITS`, `_FP_WFRACXBITS_D=(_FP_FRACTBITS_D - _FP_WFRAC`, `_FP_EXPBITS_D=11`, `_FP_EXPBIAS_D=1023`, `_FP_EXPMAX_D=2047. Data structures/types include float`, `_FP_STRUCT_LAYOUT`.

## Control Flow
This header is macro-expanded by soft-fp operations; unpack macros split sign/exponent/fraction words, operation macros transform the fields, and pack macros rebuild the destination representation.

## Dependencies
Has no explicit include dependency beyond the enclosing uClibc build rules and assembler/compiler defaults.

## Integration Points
Integrated by soft-fp math build rules and libm routines that need software IEEE-754 operations on SPARC64 long/double precision values.

## Risks
Register offsets, stack bias, and frame sizes are ABI-sensitive; small changes can silently break unwinding, signal return, or context switching. Trap numbers and syscall error polarity must match the running SPARC Linux ABI.

## Test/Build Signals
Compile representative public headers that include this bits/sys header under the relevant feature-test macros. Soft-fp/libm tests should include normal, zero, subnormal, infinity, and NaN cases.
