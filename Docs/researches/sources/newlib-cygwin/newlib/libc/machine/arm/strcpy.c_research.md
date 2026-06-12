# Research: sources/newlib-cygwin/newlib/libc/machine/arm/strcpy.c

## Purpose
Provides ARM-specific `strcpy` selection and, for suitable ARM targets, an inline-assembly implementation optimized for word-at-a-time copying.

## Important APIs/Data Structures
Exports `strcpy(char *dst, const char *src)`. The optimized body keeps the original destination for return, aligns the source, uses a `0x01010101` constant for NUL-byte detection, and copies either bytes or words depending on source/destination alignment.

## Control Flow
Configuration branches include the generic `../../string/strcpy.c` for Thumb-only or size-preferring cases. The optimized path copies leading bytes until the source is word-aligned, handles destination alignment, uses a word loop with zero-byte detection, then copies the final bytes including the terminating NUL.

## Dependencies
Depends on `_ansi.h`, `<string.h>`, compiler architecture macros, and ARM inline assembly accepted by GCC-compatible compilers. Some paths depend on ARMv7 prefetch or instruction availability through preprocessor guards.

## Integration Points
Integrated as the ARM machine override for newlib `strcpy`; when not suitable, it directly includes the generic string implementation to maintain symbol coverage.

## Risks
Risks include inline-assembly constraints, undefined behavior from word reads past the terminator on protected memory, destination alignment handling, and preserving the exact return value. Generic fallback selection must avoid duplicate symbols.

## Test/Build Signals
Build tests should compile both optimized and fallback configurations. Runtime signals should include overlapping-address negative tests only if documented, plus normal `strcpy` tests for unaligned source/destination, empty strings, and terminators at each word byte.
