# Research: sources/newlib-cygwin/newlib/libc/iconv/lib/aliasesbi.c

## Purpose
Defines the built-in encoding alias table used by iconv name resolution. The file is generated and should not be hand-edited.

## Important APIs/data structures
Exports the global string array `_iconv_aliases`. Each enabled encoding contributes one newline-terminated row containing the canonical `ICONV_ENCODING_*` name followed by aliases such as `utf8`, `ascii`, or `ucs4le`.

## Control flow
There is no runtime control flow in this file. Preprocessor conditionals include rows only when either the from-encoding or to-encoding feature macro for that encoding is defined.

## Dependencies
Depends on `_ansi.h` and `encnames.h`. The feature macros are generated or supplied by the iconv build configuration.

## Integration points
`aliasesi.c` searches `_iconv_aliases` after canonicalizing caller-provided names. `iconv_open` then uses the resolved canonical name to choose null conversion or UCS-based conversion.

## Risks
Because this is a generated table, manual changes can be overwritten or desynchronize with CES registration. The lookup is string-based, so spacing and newline boundaries are semantically important. Alias case normalization occurs before lookup, but aliases in this table still need canonical underscore forms when expected.

## Test/build signals
Build signals are the presence of the appropriate `_ICONV_FROM_ENCODING_*` or `_ICONV_TO_ENCODING_*` macros. Tests should verify that common aliases like `utf-8`, `utf8`, `ascii`, `us`, `ucs-4le`, and canonical names resolve when their encoding is enabled and fail when it is not.
