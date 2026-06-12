# Research: sources/uclibc-ng/libc/misc/uchar/c16rtomb.c

## Purpose

`sources/uclibc-ng/libc/misc/uchar/c16rtomb.c` converts one UTF-16 code unit sequence into the active multibyte encoding, preserving a pending high surrogate in `mbstate_t` when necessary. The implementation is imported from musl and provides C11 `<uchar.h>` compatibility for uClibc-ng.

## Important APIs and Data Structures

Important APIs and data structures are `char16_t`, `mbstate_t`, `a static internal_state`, `surrogate arithmetic for 0xd800..0xdfff`, `and delegation to wcrtomb. The public API is c16rtomb and the return values follow the multibyte conversion conventions`, `including (size_t)-1`, `(size_t)-2`, `or (size_t)-3` where applicable.

## Control Flow

It chooses caller state or a static state, handles reset calls with `s == NULL`, stores a pending high surrogate, combines a valid low surrogate into a full `wchar_t`, and reports `EILSEQ` on malformed surrogate order.

## Dependencies

It depends on `<uchar.h>`, `<wchar.h>`, `and for error paths <errno.h>. The actual locale and multibyte encoding behavior is supplied by uClibc-ng's mbrtowc and wcrtomb` implementations in the wchar subsystem.

## Integration Points

The file integrates the uchar API surface with the existing wchar conversion engine. `Makefile.in` includes it only when `UCLIBC_HAS_UCHAR` is enabled.

## Risks

Risks include state aliasing because `mbstate_t` is cast to `unsigned *`, static fallback state is not independently thread-local, and surrogate sequencing errors must reset state exactly. Behavior also inherits any limitations of `wchar_t` width and the active locale conversion implementation.

## Test and Build Signals

Build signals are `<uchar.h>` feature builds with `UCLIBC_HAS_UCHAR`. Test signals should include reset calls, ASCII, BMP code points, non-BMP surrogate pairs, invalid isolated surrogate halves, incomplete multibyte input, and locale-dependent error reporting.
