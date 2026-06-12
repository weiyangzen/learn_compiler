# Research: sources/newlib-cygwin/newlib/libc/ctype/towlower.c

## Purpose
This file implements the public C99 `towlower(wint_t c)` entry point for converting an uppercase wide character to its lowercase equivalent. It is the non-locale-specific wrapper documented together with `towlower_l`, and it preserves characters that have no lowercase mapping.

## Important APIs/data structures
- `wint_t towlower(wint_t c)` is the exported API implemented here.
- `WCT_TOLOWER` is the wide-character translation selector used when multibyte/wide-character support is enabled.
- `towctrans(c, WCT_TOLOWER)` supplies the Unicode-table-backed conversion path under `_MB_CAPABLE`.
- `tolower((int)c)` supplies the narrow fallback for low byte values when `_MB_CAPABLE` is not defined.

## Control flow
The function has a compile-time split. With `_MB_CAPABLE`, it delegates all conversion behavior to `towctrans`. Without `_MB_CAPABLE`, it converts only characters below `0x00ff` through the narrow `tolower` function and returns all larger code points unchanged.

## Dependencies
The file includes `<_ansi.h>`, `<ctype.h>`, `<wctype.h>`, and `local.h`. The multibyte path depends on the wide translation constants and `towctrans`; the fallback path depends on the standard narrow ctype conversion API.

## Integration points
`towlower` integrates with the wider newlib wide-character ctype layer as the public locale-neutral lowercase conversion function. Locale-specific code in `towlower_l.c` delegates back to this function on non-`_MB_CAPABLE` builds, while `_MB_CAPABLE` builds route through the shared `towctrans` conversion mechanism.

## Risks
The fallback branch only applies narrow `tolower` semantics for values less than `0x00ff`, so non-multibyte builds do not provide full Unicode case conversion. The boundary check excludes `0x00ff` itself, which is intentional in the code but important for compatibility expectations. Correctness for `_MB_CAPABLE` builds depends on the translation IDs in `local.h` staying aligned with `towctrans`.

## Test/build signals
Relevant build signals are whether `_MB_CAPABLE` is defined and whether the ctype object list includes this file. Behavior can be checked by compiling both branches and testing ASCII uppercase input, unchanged non-uppercase input, and a wide uppercase character that requires the `towctrans` Unicode path.
