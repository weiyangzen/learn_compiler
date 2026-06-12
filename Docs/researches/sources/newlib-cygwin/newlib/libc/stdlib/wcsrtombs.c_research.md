# Research: sources/newlib-cygwin/newlib/libc/stdlib/wcsrtombs.c

## Purpose
Implements `wcsrtombs` and `_wcsrtombs_r` as unbounded-wide-count wrappers over `wcsnrtombs`.

## Important APIs/Data Structures
Exports `_wcsrtombs_r(struct _reent *, char *, const wchar_t **, size_t, mbstate_t *)` and public `wcsrtombs`.

## Control Flow
Both functions call `_wcsnrtombs_r` with `nwc = (size_t)-1`, preserving the destination, source pointer, byte length, and conversion state arguments.

## Dependencies
Includes `<reent.h>`, `<newlib.h>`, and `<wchar.h>`. Depends on `_wcsnrtombs_r` from `wcsnrtombs.c`.

## Integration Points
Provides the C99 restartable wide-string conversion API while sharing all implementation details with the POSIX bounded-count variant.

## Risks
All conversion and state risks are inherited from `wcsnrtombs.c`. Passing `(size_t)-1` assumes the worker treats it as practically unlimited.

## Test/Build Signals
Tests should mirror `wcsnrtombs` with no `nwc` limit: full conversion, null destination count, partial byte buffers, invalid characters, and source pointer updates.
