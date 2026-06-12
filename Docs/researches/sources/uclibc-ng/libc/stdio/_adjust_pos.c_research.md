# Research: sources/uclibc-ng/libc/stdio/_adjust_pos.c

## Purpose
Adjusts file positions reported by seek/tell operations to account for stdio buffers and ungot characters.

## Important APIs/Data Structures
`__stdio_adjust_position(FILE *stream, __offmax_t *pos)` mutates `*pos` and returns a correction/error indicator.

## Control Flow
It computes corrections from reading flags, wide unget widths, multibyte state, and buffered read/write offsets, then checks overflow/underflow.

## Dependencies
Depends on `_stdio.h`, `EOVERFLOW`, buffer macros, and optional wchar/mbstate fields.

## Integration Points
Used by ftell/fseek implementations outside this subset to reconcile kernel offset with stdio state.

## Risks
Wide ungetc and incomplete multibyte state can make positions undefined; overflow detection must be exact for large-file builds.

## Test/Build Signals
Tests should cover read buffers, write buffers, narrow/wide ungetc, append/update streams, and unrepresentable offsets.
