# Research: sources/newlib-cygwin/newlib/libc/ctype/towlower_l.c

## Purpose
This file implements `towlower_l(wint_t c, struct __locale_t *locale)`, the POSIX locale-parameterized form of wide lowercase conversion. It mirrors `towlower` but accepts an explicit locale object.

## Important APIs/data structures
- `wint_t towlower_l(wint_t c, struct __locale_t *locale)` is the exported locale-aware API.
- `struct __locale_t *locale` carries the explicit locale object; the documentation states that invalid locales or `LC_GLOBAL_LOCALE` have undefined behavior.
- `WCT_TOLOWER` selects lowercase translation in the wide-character translation layer.

## Control flow
The function is entirely a compile-time wrapper. With `_MB_CAPABLE`, it returns `towctrans_l(c, WCT_TOLOWER, locale)`. Without `_MB_CAPABLE`, it ignores the locale parameter and returns `towlower(c)`.

## Dependencies
The file includes `<_ansi.h>`, `<newlib.h>`, `<wctype.h>`, and `local.h`. Its multibyte implementation depends on `towctrans_l`; its fallback depends on the non-locale `towlower` symbol being available.

## Integration points
This is the locale-specific facade for lowercase wide-character conversion. It integrates with the shared translation layer through `towctrans_l` and with the non-multibyte fallback path through `towlower`. It also participates in the pair documented from `towlower.c`.

## Risks
The locale object is not validated in this wrapper, matching the documented undefined behavior for invalid inputs. In non-`_MB_CAPABLE` builds, the locale has no effect, so locale-sensitive expectations will not be met. Any mismatch between `WCT_TOLOWER` and `towctrans_l` semantics would affect all callers.

## Test/build signals
Build coverage should exercise both `_MB_CAPABLE` and non-`_MB_CAPABLE` configurations. Runtime tests should compare `towlower_l` with `towlower` for locale-independent mappings and verify that `_MB_CAPABLE` builds route a non-ASCII uppercase character through the wide translation path.
