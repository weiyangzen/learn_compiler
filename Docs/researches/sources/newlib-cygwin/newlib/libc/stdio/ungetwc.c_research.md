# Research: sources/newlib-cygwin/newlib/libc/stdio/ungetwc.c

## Purpose

`ungetwc.c` implements wide-character pushback for stdio streams. It converts a `wint_t` to its multibyte representation and pushes the bytes back through `_ungetc_r()` in reverse order.

## Important APIs and Data Structures

- `_ungetwc_r(struct _reent *, wint_t, FILE *)` is the reentrant implementation.
- `ungetwc(wint_t, FILE *)` initializes stdio and delegates through `_REENT`.
- `char buf[MB_LEN_MAX]` holds the multibyte encoding.
- `fp->_mbstate` tracks conversion state for `_wcrtomb_r()`.

## Control Flow

The function locks the stream and orients it wide with `ORIENT(fp, 1)`. `WEOF` leaves the stream unchanged and returns `WEOF`. Otherwise `_wcrtomb_r()` converts the wide character into bytes. Conversion failure sets `__SERR` and returns `WEOF`. On conversion success, the function walks the byte sequence backward, calling `_ungetc_r()` for each byte so that later reads reconstruct the original multibyte sequence in forward order. Any byte pushback failure changes the return to `WEOF`.

## Dependencies

The file depends on `_ansi.h`, `reent.h`, `errno.h`, `limits.h`, `stdio.h`, `stdlib.h`, `wchar.h`, and `local.h`. It calls `_wcrtomb_r`, `_ungetc_r`, `CHECK_INIT`, `ORIENT`, and file-locking macros.

## Integration Points

Wide scanners and readers can use this to return a wide character to a stream while reusing byte-level pushback infrastructure from `ungetc.c`. It also participates in stream orientation rules shared by wide stdio.

## Risks

Nested locking matters because `_ungetwc_r()` holds the stream lock while calling `_ungetc_r()`, so the lock must be recursive or compatible with newlib's flock macros. Conversion state changes through `fp->_mbstate`; invalid wide characters mark stream error. Partial byte pushback failure can leave some bytes already pushed.

## Test and Build Signals

Runtime signals include successful round-trip of single-byte and multibyte wide characters, `WEOF` no-op behavior, stream error on conversion failure, and correct reconstruction order. Build signals include availability of `MB_LEN_MAX`, wide-character conversion support, and lock behavior under multithreaded builds.
