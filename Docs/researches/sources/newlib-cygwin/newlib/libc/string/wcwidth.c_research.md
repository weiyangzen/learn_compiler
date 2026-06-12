# Research: sources/newlib-cygwin/newlib/libc/string/wcwidth.c

## Purpose
`wcwidth` and helper `__wcwidth` calculate terminal cell width for one wide character, using Unicode interval tables when multibyte support is enabled and falling back to `iswprint`/`iswcntrl` classification otherwise.

## Important APIs/Data Structures
Exports `int wcwidth(wint_t wc)` and `int __wcwidth(wint_t ucs)`. Important data structures are the local `struct interval { int first; int last; }` arrays included from `ambiguous.t`, `combining.t`, and `wide.t`, plus the `bisearch` interval lookup helper.

## Control Flow
With `_MB_CAPABLE`, `wcwidth` first converts Japanese encodings through `_jp2uc`, then `__wcwidth` handles NUL, printable ASCII, C0/C1 controls, surrogate code points, CJK ambiguous-width mode, combining ranges, and wide/fullwidth ranges before returning 1 or 2. Without `_MB_CAPABLE`, it returns 1 for printable characters, 0 for controls or NUL, and -1 otherwise.

## Dependencies
Includes `<_ansi.h>`, `<wchar.h>`, conditionally `<wctype.h>`, and `local.h`. It depends on generated Unicode range tables and locale helpers such as `__locale_cjk_lang()` and `_jp2uc()` from the surrounding string/locale implementation.

## Integration Points
`wcwidth` is the public POSIX/SUS entry point used by `wcswidth` and terminal-facing code. `__wcwidth` is an internal helper that lets other newlib code bypass the `_jp2uc` public wrapper when it already has Unicode code points.

## Risks
Unicode table staleness, ambiguous-width locale policy, and surrogate rejection are the main semantic risks. The fallback branch has a notable divergence from POSIX wording because it returns 0 for non-NUL control characters after `iswcntrl`, while the multibyte branch returns -1 for those controls.

## Test/Build Signals
Build signals include successful inclusion of `ambiguous.t`, `combining.t`, and `wide.t` under `_MB_CAPABLE`. Tests should cover ASCII, NUL, C0/C1 controls, surrogates, combining marks, CJK wide characters, ambiguous characters under CJK and non-CJK locales, and non-multibyte builds.
