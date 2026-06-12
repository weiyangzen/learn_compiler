# Research: sources/newlib-cygwin/newlib/libc/include/ssp/stdlib.h

## Purpose
This header fortifies multibyte and wide-character conversion functions declared from the stdlib area.

## Important APIs/data structures
It wraps `mbstowcs`, `wcstombs`, and `wctomb`, checking destination buffers against element counts and `MB_CUR_MAX`.

## Control flow
All wrappers are emitted only when `__SSP_FORTIFY_LEVEL > 0`. `mbstowcs` and `wctomb` skip destination checks when the destination pointer is `NULL`; `wcstombs` uses the shared raw redirect helper with the same condition.

## Dependencies
It includes `<ssp/ssp.h>` and assumes `wchar_t`, `size_t`, and `MB_CUR_MAX` are visible from the including context.

## Integration points
`stdlib.h` includes this file under fortify. The wrappers protect conversion APIs that write to caller-provided buffers.

## Risks
Buffer-size checks must account for wide-character element width. `MB_CUR_MAX` is locale-dependent, so conservative checking is important.

## Test/build signals
Fortify tests should cover NULL destination size queries and real conversions into buffers that are too small, exact-sized, and larger than needed.
