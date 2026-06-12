# Research: sources/newlib-cygwin/newlib/libc/stdlib/btowc.c

## Purpose
`btowc.c` converts a single byte, represented as an `int`, into a wide character using the current multibyte conversion machinery.

## Important APIs/Data Structures
`btowc(int c)` returns `WEOF` for `EOF` or invalid conversion, otherwise the converted `wint_t`. It uses `mbstate_t`, `wchar_t`, `_REENT_CHECK_MISC`, and `__MBTOWC`.

## Control Flow
The function rejects `EOF`, casts the byte to `unsigned char`, zeroes a local conversion state, ensures miscellaneous reentrancy data is initialized, converts one byte with `__MBTOWC`, returns `WEOF` unless the conversion consumed 0 or 1 byte, and otherwise returns the wide character.

## Dependencies
It depends on `wchar.h`, `stdlib.h`, `stdio.h`, `reent.h`, `string.h`, `local.h`, `_REENT`, and the configured multibyte conversion backend.

## Integration Points
It bridges byte-oriented input and wide-character APIs in the stdlib/wchar conversion layer.

## Risks
Behavior depends on the active locale/encoding implementation behind `__MBTOWC`. The local state is reset for every call, so stateful encodings may only accept initial-state single-byte sequences.

## Test/Build Signals
Tests should cover `EOF`, ASCII/single-byte success, invalid bytes in the active locale, and conversion results under different multibyte configurations.
