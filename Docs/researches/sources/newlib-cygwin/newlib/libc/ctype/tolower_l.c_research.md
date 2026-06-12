# Research: sources/newlib-cygwin/newlib/libc/ctype/tolower_l.c

## Purpose
This file implements locale-aware byte tolower_l conversion, including optional extended single-byte charset handling.

## Important APIs/Data Structures
The exported API is tolower_l(int c, struct __locale_t *locale). In basic builds it uses isupper_l and ASCII arithmetic; with ISO/Windows extended charsets it can convert one-byte multibyte sequences through towlower_l.

## Control Flow
ASCII bytes are converted by direct 'A' to 'a' arithmetic when isupper_l is true. For non-ASCII single-byte locales, it converts the byte to wchar_t, applies towlower_l, and converts back if the result fits in one byte.

## Dependencies
It depends on _ansi.h, ctype.h, and, for extended charset builds, limits.h, stdio.h, stdlib.h, wctype.h, wchar.h. The _l variant also depends on locale internals, locale mbtowc/wctomb hooks, mbstate_t, and _REENT.

## Integration Points
It is compiled through ctype/Makefile.inc and is used by byte APIs and by fallback paths in wide transformation code when _MB_CAPABLE is disabled.

## Risks
The extended path depends on conversion state and only updates c when both conversions succeed with length 1. EOF, invalid locale objects in the _l variant, and high-bit signed inputs need boundary tests.

## Test/Build Signals
Build signals are ASCII conversion tests, EOF preservation, parity between locale and non-locale paths under the global locale, and extended single-byte locale tests when enabled.
