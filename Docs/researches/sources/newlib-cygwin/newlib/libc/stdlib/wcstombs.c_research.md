# Research: sources/newlib-cygwin/newlib/libc/stdlib/wcstombs.c

## Purpose
Provides public `wcstombs`, using restartable multibyte conversion when `_MB_CAPABLE` is enabled and a minimal single-byte cast loop otherwise.

## Important APIs/Data Structures
Exports `wcstombs(char *, const wchar_t *, size_t)` unless `_REENT_ONLY`. Uses local `mbstate_t state` for multibyte-capable builds.

## Control Flow
With `_MB_CAPABLE`, it initializes `state.__count = 0` and calls `_wcstombs_r`. Without multibyte support, it copies wide characters to `char` until null or byte limit and returns the count copied.

## Dependencies
Includes `<newlib.h>`, `<stdlib.h>`, and `<wchar.h>`. Depends on `_wcstombs_r` in multibyte-capable builds.

## Integration Points
Non-restartable standard API layered above Newlib's reentrant conversion worker.

## Risks
The fallback path assumes every wide character fits in one byte. The documented null `s` behavior is handled by `_wcstombs_r` in multibyte builds but not by the fallback loop.

## Test/Build Signals
Tests should cover `_MB_CAPABLE` and non-capable builds, null destination counting, zero length, invalid characters, truncation, and null termination.
