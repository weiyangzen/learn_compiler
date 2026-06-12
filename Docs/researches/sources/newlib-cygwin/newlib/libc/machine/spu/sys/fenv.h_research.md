# Research: sources/newlib-cygwin/newlib/libc/machine/spu/sys/fenv.h

## Purpose

`sources/newlib-cygwin/newlib/libc/machine/spu/sys/fenv.h` defines SPU floating-point exception and rounding-mode bitmasks for `<fenv.h>`.

## Important APIs and Data Structures

- Important macros: `FE_ALL_EXCEPT`, `FE_ALL_EXCEPT_DBL`, `FE_ALL_EXCEPT_DBL_1`, `FE_ALL_EXCEPT_SNGL`, `FE_ALL_EXCEPT_SNGL_1`, `FE_ALL_EXCEPT_SNGL_2`, `FE_ALL_EXCEPT_SNGL_3`, `FE_DFL_ENV`, `FE_DIFF_SNGL`, `FE_DIFF_SNGL_1`, `FE_DIFF_SNGL_2`, `FE_DIFF_SNGL_3`.

## Control Flow

This file is consumed by inclusion or by the build system; there is no standalone runtime control flow beyond macro expansion, declarations, or exported assembly entry points.

## Dependencies

The file depends on newlib machine-port build and header inclusion conventions.

## Integration Points

This file contributes SPU machine-specific headers or utility code consumed by the rest of the SPU libc port.

## Risks

Numeric constants and structure layouts must remain ABI-compatible with SPU/Linux expectations.

## Test and Build Signals

Source size signal: 144 lines. header consumers should compile under C and C++ where guarded and validate ABI constants against target headers.
