# Research: sources/newlib-cygwin/newlib/libc/stdlib/wctomb.c

## Purpose
Public `wctomb` wrapper converting one wide character to the current multibyte encoding.

## Important APIs/Data Structures
`wctomb(char *s, wchar_t wchar)` uses `_REENT_WCTOMB_STATE`, optional `_tls_wctomb_state`, `__WCTOMB`, and `errno`/`EILSEQ` in non-multibyte builds.

## Control Flow
When `_MB_CAPABLE` is enabled it checks reentrancy state and delegates to the selected backend with persistent conversion state; otherwise NULL destination returns zero and only values below 256 convert to one byte.

## Dependencies
Includes `<newlib.h>`, `<stdlib.h>`, `<errno.h>`, and `local.h`; behavior is gated by `_REENT_ONLY`, `_MB_CAPABLE`, and `_REENT_THREAD_LOCAL`.

## Integration Points
Public API over `_wctomb_r`/`__WCTOMB`, sharing locale and state behavior with other multibyte conversion functions.

## Risks
Stateful encodings depend on persistent `_REENT_WCTOMB_STATE`; non-MB builds must still reject out-of-range wide values with `EILSEQ`.

## Test/Build Signals
Build with and without `_MB_CAPABLE`; runtime tests should cover NULL destination, ASCII conversion, invalid values, stateful encodings, and thread-local reentrancy mode.

## Source Notes
This report is based only on `sources/newlib-cygwin/newlib/libc/stdlib/wctomb.c` from work item `group_006663`. The source has 77 line(s); extracted symbols: `wctomb`.
