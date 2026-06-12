# Research: sources/newlib-cygwin/newlib/libc/stdio64/fgetpos64.c

## Purpose
`fgetpos64.c` records a large-file stream position in `_fpos64_t` form.

## Important APIs/Data Structures
`_fgetpos64_r(struct _reent *, FILE *, _fpos64_t *)` and optional `fgetpos64(FILE *, _fpos64_t *)` are the exported APIs. The only stored data is the `_fpos64_t` returned by `_ftello64_r`.

## Control Flow
The function calls `_ftello64_r`, stores the returned offset through `pos`, returns 0 when the offset is not `-1`, and returns 1 on failure.

## Dependencies
It depends on `stdio.h`, `__LARGE64_FILES`, `_ftello64_r`, `_REENT`, and `_fpos64_t` definitions.

## Integration Points
It is the position-capture half of the `fgetpos64`/`fsetpos64` pair and shares semantics with `ftello64` for large-file streams.

## Risks
The function writes `*pos` before determining failure, so callers should only trust it on a zero return. All stream support checks and `errno` assignment are delegated to `_ftello64_r`.

## Test/Build Signals
Build signals require `__LARGE64_FILES`. Runtime tests should confirm success on `fopen64`/`fdopen64` streams, failure on non-seekable streams, and compatibility with `fsetpos64`.
