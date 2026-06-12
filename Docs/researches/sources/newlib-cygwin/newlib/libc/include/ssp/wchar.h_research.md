# Research: sources/newlib-cygwin/newlib/libc/include/ssp/wchar.h

## Purpose
This header fortifies wide-character copying, filling, conversion, and input functions.

## Important APIs/data structures
It wraps `wcpcpy`, `wcpncpy`, `wcscpy`, `wcscat`, `wcsncpy`, `wcsncat`, `wmemcpy`, `wmemmove`, `wmempcpy`, `wmemset`, `wcrtomb`, `mbsrtowcs`, `wcsrtombs`, `mbsnrtowcs`, `wcsnrtombs`, `fgetws`, and `fgetws_unlocked`.

## Control flow
Fortified wrappers are emitted only when `__SSP_FORTIFY_LEVEL > 0`. The helper macros multiply wide-character element counts by `sizeof(wchar_t)` before checking object sizes.

## Dependencies
It includes `<sys/cdefs.h>` and `<ssp/ssp.h>`, and assumes wide-character types, `mbstate_t`, `__FILE`, and `wcslen` are visible.

## Integration points
Wide-character public headers can include this file under fortify to protect APIs that write `wchar_t` arrays or multibyte buffers.

## Risks
Confusing byte lengths and wide-character counts can create false positives or missed overflows. Conversion APIs with nullable destinations need conditional checks.

## Test/build signals
Fortify tests should cover wide string copies, wide memory operations, conversion size-query calls with NULL buffers, and `fgetws` into bounded buffers.
