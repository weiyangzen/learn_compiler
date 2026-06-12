# Research: sources/uclibc-ng/libc/sysdeps/linux/sparc64/soft-fp/single.h

## Purpose

`single.h` describes the IEEE single-precision format for SPARC64 soft-fp code: fraction/exponent widths, bias values, NaN bits, packing/unpacking macros, and canonical union layout.

## Important APIs and Data Structures

Visible declarations include macros `SOFT_FP_SINGLE_H`, `_FP_FRACTBITS_S`, `_FP_FRACTBITS_DW_S`, `_FP_FRACBITS_S`, `_FP_FRACXBITS_S`, `_FP_WFRACBITS_S`, `_FP_WFRACXBITS_S`, `_FP_EXPBITS_S`, `_FP_EXPBIAS_S`, `_FP_EXPMAX_S`, `_FP_QNANBIT_S`, `_FP_QNANBIT_SH_S`, `_FP_IMPLBIT_S`, `_FP_IMPLBIT_SH_S`, `_FP_OVERFLOW_S`, `_FP_WFRACBITS_DW_S`, `_FP_WFRACXBITS_DW_S`, `_FP_HIGHBIT_DW_S`, `and 31 more`, `types or tagged layouts _FP_UNION_S`, `_FP_STRUCT_LAYOUT`, functions none detected, and assembly/public labels none detected. Direct include inputs are none detected.

## Control Flow

Header behavior is preprocessor-driven. Include guards and feature-test conditions select the single-precision floating-point representation visible to libc internals or applications; notable gates are `SOFT_FP_SINGLE_H`, `_FP_W_TYPE_SIZE < 32`, `_FP_W_TYPE_SIZE < 64`, `__BYTE_ORDER == __BIG_ENDIAN`. There is no runtime loop, but the chosen constants and layouts determine how compiled callers interact with the kernel and libc ABI.

## Dependencies

The file depends on the SPARC64 Linux ABI, compiler preprocessing, and local include inputs none detected. For public `bits/` and `sys/` headers, surrounding uClibc headers supply feature macros, typedef bases, errno, and syscall wrapper conventions.

## Integration Points

It integrates into the uClibc-ng SPARC64 sysdeps include surface. Code that includes the corresponding public header receives these ABI constants, structure layouts, or inline helpers, so changes propagate into user objects as well as adjacent libc assembly and C wrappers.

## Risks

Risks are off-by-one fraction/exponent constants, endian-dependent union field order, and NaN/inf classification differences. These failures usually appear as subtle arithmetic or conversion mismatches rather than build errors.

## Test and Build Signals

Useful signals are preprocessing the header with representative feature macros, compiling simple consumers, checking structure sizes and offsets against the expected kernel ABI, and building the target sysdeps tree with both static and shared libc configurations where applicable.
