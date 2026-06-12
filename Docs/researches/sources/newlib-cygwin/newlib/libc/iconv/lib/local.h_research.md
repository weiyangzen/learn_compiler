# Research: sources/newlib-cygwin/newlib/libc/iconv/lib/local.h

## Purpose
Collects local iconv constants, shared UCS typedefs, and utility macros used by the iconv implementation.

## Important APIs/data structures
Defines file/path constants `ICONV_ALIASES_FNAME`, `ICONV_SUBDIR`, and `ICONV_DATA_EXT`; `ICONV_ZERO_MB_STATE_T`; `ICONV_MB_LEN_MAX`; typedefs `ucs2_t` and `ucs4_t`; and declares `_iconv_aliases`.

## Control flow
No runtime flow. The preprocessor selects a compound literal zero initializer for GCC and falls back to a brace initializer otherwise. It ensures `ICONV_MB_LEN_MAX` is at least six.

## Dependencies
Depends on `_ansi.h`, `reent.h`, `sys/types.h`, and `limits.h`.

## Integration points
Used by iconv core, CES converters, alias resolution, NLS helpers, and null conversion. Its UCS typedefs are the common bridge across all UCS-based converter code.

## Risks
The `ICONV_ZERO_MB_STATE_T` macro assumes a particular `mbstate_t` shape under GCC. `ICONV_MB_LEN_MAX` intentionally supports six-byte UTF-8, which may exceed modern Unicode expectations.

## Test/build signals
Compile tests should cover GCC and non-GCC initializer forms. Runtime signals include correct state reset behavior and enough scratch-buffer space in UCS conversion for the largest emitted multibyte sequence.
