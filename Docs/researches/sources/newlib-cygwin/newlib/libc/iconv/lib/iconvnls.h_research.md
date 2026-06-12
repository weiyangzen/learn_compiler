# Research: sources/newlib-cygwin/newlib/libc/iconv/lib/iconvnls.h

## Purpose
For multibyte-capable builds, ensures the internal UCS encoding needed for `wchar_t` conversions is enabled in the iconv build.

## Important APIs/data structures
Defines `_ICONV_FROM_ENCODING_UCS_4_INTERNAL` and `_ICONV_TO_ENCODING_UCS_4_INTERNAL` when `WCHAR_MAX > 0xffff`; otherwise defines the corresponding UCS-2 internal macros when `WCHAR_MAX > 0xff`.

## Control flow
The preprocessor checks `_MB_CAPABLE`, inspects `WCHAR_MAX`, defines required encoding feature macros, or emits an error for one-byte wide characters.

## Dependencies
Depends on `newlib.h` and the availability of `WCHAR_MAX` in the preprocessing environment.

## Integration points
Included by `iconvnls.c` so `_iconv_nls_open` can rely on internal wide-character encodings being compiled into the converter registry.

## Risks
If included too late relative to generated converter registration, the macro definitions may not affect the intended sources. The one-byte `wchar_t` case is a hard build error for `_MB_CAPABLE`.

## Test/build signals
Build matrix should cover targets with 16-bit and 32-bit `wchar_t`. The expected signal is that NLS open can create both directions between the locale encoding and the selected internal UCS encoding.
