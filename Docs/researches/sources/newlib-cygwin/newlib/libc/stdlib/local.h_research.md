# Research: sources/newlib-cygwin/newlib/libc/stdlib/local.h

## Purpose

`local.h` centralizes internal multibyte/wide-character conversion hooks for the stdlib conversion files.

## Important APIs/Data Structures

- `__WCTOMB` and `__MBTOWC` select the active wide-to-multibyte and multibyte-to-wide conversion routines.
- The header pulls in locale and wide-character declarations used by the conversion wrappers.

## Control Flow

There is no runtime flow. Preprocessor definitions choose conversion backends and make those names available to `mblen`, `mbtowc`, `mbrtowc`, `mbstowcs`, and related files.

## Dependencies

`../locale/setlocale.h` provides locale internals, and `wchar.h` supplies `wchar_t`/`mbstate_t` declarations.

## Integration Points

The stdlib multibyte conversion files include this header so they call one consistent locale-sensitive backend. It is the small coordination point between locale state and the public conversion APIs.

## Risks

- Changing `__MBTOWC` or `__WCTOMB` affects every multibyte conversion wrapper.
- The header must avoid conflicting with public `<wchar.h>` declarations while still exposing internal hooks.

## Test/Build Signals

Compile all multibyte conversion files together under `_MB_CAPABLE`, size-optimized, and non-multibyte configurations. Runtime signals come from locale-specific conversion tests through the public wrappers.
