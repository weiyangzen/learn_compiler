# Research: sources/uclibc-ng/libc/stdio/_fpmaxtostr.h

## Purpose
Declares the floating-point formatting helper used by printf internals.

## Important APIs/Data Structures
Exposes `_fpmaxtostr(FILE *fp, __fpmax_t x, struct printf_info *info, fp_outfunc_t fp_outfunc)` with return type depending on floating support configuration.

## Control Flow
The header selects types and prototypes; actual formatting flow is in `_fpmaxtostr.c`.

## Dependencies
Depends on `<features.h>`, `<stddef.h>`, `<stdint.h>`, `<stdio.h>`, `<printf.h>`, `and <sys/types.h>`.

## Integration Points
Included by `_vfprintf.c so %f`, `%e`, `%g`, and hexadecimal float conversions can share one helper.

## Risks
Prototype/config mismatches between this header and `_fpmaxtostr.c` would break formatted floating output at link or ABI level.

## Test/Build Signals
Build signal is successful printf object compilation with and without float support; tests are printf floating-format coverage.
