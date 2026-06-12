# Research: sources/newlib-cygwin/newlib/libc/stdlib/dtoa.c

## Purpose
`dtoa.c` implements David Gay's double-to-decimal conversion algorithm for newlib's `printf`, `ecvt`, `fcvt`, and related formatting paths.

## Important APIs/Data Structures
`_dtoa_r(struct _reent *, double, int mode, int ndigits, int *decpt, int *sign, char **rve)` returns a digit string allocated from reentrant multiprecision storage. Internal `quorem(_Bigint *, _Bigint *)` computes one quotient digit. It uses `_Bigint` helpers such as `d2b`, `Bfree`, `eBalloc`, `i2b`, `pow5mult`, `lshift`, `multadd`, `cmp`, and `diff`.

## Control Flow
The converter frees any prior result buffer, records and clears the sign bit, handles Infinity/NaN and zero, converts the binary double to a multiprecision integer, estimates decimal exponent `k`, selects behavior from modes 0 through 9, tries a fast floating-point digit path for short requested outputs, falls back to multiprecision scaling by powers of two and five, generates digits with shortest-string or fixed-count stopping rules, rounds ties according to mode/rounding assumptions, frees temporary bigints, sets `decpt` and `rve`, and returns the result string.

## Dependencies
It depends on `_ansi.h`, `stdlib.h`, `reent.h`, `string.h`, `mprec.h`, `_REENT_CHECK_MP`, reentrant multiprecision allocation fields, target floating-format macros such as `IEEE_Arith`, `VAX`, `IBM`, `_DOUBLE_IS_32BITS`, `Sudden_Underflow`, `Pack_32`, and rounding macros.

## Integration Points
`ecvtbuf.c`, `dtoastub.c`, and formatted I/O conversion paths use `_dtoa_r` as the central binary-to-decimal engine. The returned buffer is managed through the reentrancy multiprecision state.

## Risks
Correct rounding is highly sensitive to floating-format macros, tie handling, denormal support, and bigint memory management. Returned strings for NaN/Infinity are string literals while normal numbers use reentrant allocation. Caller misuse of result lifetime can corrupt later conversions.

## Test/Build Signals
Tests should include round-trip shortest conversions, fixed significant digits, fixed fractional digits, NaN, Infinity, signed zero, denormals, powers of ten/two, tie rounding, and repeated calls that free prior reentrant buffers.
