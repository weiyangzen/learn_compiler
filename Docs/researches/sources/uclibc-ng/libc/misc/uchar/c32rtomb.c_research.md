# Research: sources/uclibc-ng/libc/misc/uchar/c32rtomb.c

## Purpose

`sources/uclibc-ng/libc/misc/uchar/c32rtomb.c` converts one UTF-32 code point to the active multibyte encoding. The implementation is imported from musl and provides C11 `<uchar.h>` compatibility for uClibc-ng.

## Important APIs and Data Structures

Important APIs and data structures are `char32_t`, `mbstate_t`, `and direct delegation to wcrtomb. The public API is c32rtomb and the return values follow the multibyte conversion conventions`, `including (size_t)-1`, `(size_t)-2`, `or (size_t)-3` where applicable.

## Control Flow

It simply passes the code point and conversion state through to `wcrtomb`, relying on the wchar conversion layer for validity and encoding behavior.

## Dependencies

It depends on `<uchar.h>`, `<wchar.h>`, `and for error paths <errno.h>. The actual locale and multibyte encoding behavior is supplied by uClibc-ng's mbrtowc and wcrtomb` implementations in the wchar subsystem.

## Integration Points

The file integrates the uchar API surface with the existing wchar conversion engine. `Makefile.in` includes it only when `UCLIBC_HAS_UCHAR` is enabled.

## Risks

Risks include state aliasing because `mbstate_t` is cast to `unsigned *`, static fallback state is not independently thread-local, and surrogate sequencing errors must reset state exactly. Behavior also inherits any limitations of `wchar_t` width and the active locale conversion implementation.

## Test and Build Signals

Build signals are `<uchar.h>` feature builds with `UCLIBC_HAS_UCHAR`. Test signals should include reset calls, ASCII, BMP code points, non-BMP surrogate pairs, invalid isolated surrogate halves, incomplete multibyte input, and locale-dependent error reporting.
