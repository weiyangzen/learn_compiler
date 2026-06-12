# Research: sources/newlib-cygwin/newlib/libc/iconv/lib/encnames.h

## Purpose
Provides generated canonical encoding-name macros for iconv. These names are the canonical strings stored in alias tables and used by CES matching.

## Important APIs/data structures
Defines `ICONV_ENCODING_*` macros for encodings including UTF-8, UTF-16 variants, UCS-2/4 variants, US-ASCII, ISO-8859 variants, KOI8 variants, Windows code pages, EUC encodings, and Big5.

## Control flow
No runtime flow exists. Include guards prevent duplicate definition.

## Dependencies
The header has no includes and is consumed by generated alias tables and conversion registration code.

## Integration points
`aliasesbi.c` uses these macros as the canonical first token of each alias row. CES registration tables must use the same canonical spelling for `ucsconv.c` name matching.

## Risks
Because this file is generated, manual edits risk being lost. A spelling mismatch between this header, alias rows, and CES registration creates user-visible `iconv_open` failures even if converter code exists.

## Test/build signals
Builds should regenerate this file consistently with enabled encodings. A useful signal is successful resolution of canonical macro values through `_iconv_resolve_encoding_name` and then successful handler lookup in the UCS conversion registry.
