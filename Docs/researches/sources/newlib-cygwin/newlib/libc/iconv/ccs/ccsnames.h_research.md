# Research: sources/newlib-cygwin/newlib/libc/iconv/ccs/ccsnames.h

## Purpose
`ccsnames.h` centralizes the string names used to identify CCS tables in Newlib iconv. It maps each generated CCS macro name to either an existing encoding-name macro from `encnames.h` or a literal CCS plane/table name for internal component tables.

## Important APIs/data structures
The file defines `ICONV_CCS_*` macros for every supported CCS table. Many are direct aliases to public encoding names, including `ICONV_CCS_BIG5`, `ICONV_CCS_CP850`, `ICONV_CCS_ISO_8859_1`, `ICONV_CCS_KOI8_R`, and `ICONV_CCS_WIN_1252`. Internal component tables use string literals, such as `"cns11643_plane1"`, `"cns11643_plane2"`, `"cns11643_plane14"`, `"jis_x0201_1976"`, `"jis_x0208_1990"`, `"jis_x0212_1990"`, and `"ksx1001"`.

## Control flow
There is no runtime control flow. Include guards prevent duplicate inclusion, and macro expansion supplies stable CCS names wherever generated table descriptors, lookup code, or external table handling need a name string.

## Dependencies
`ccsnames.h` includes `../lib/encnames.h`, which defines the public `ICONV_ENCODING_*` name macros reused for CCS tables that match a full encoding name. The literal names in this file must match generated table object metadata, external `.cct` filenames or embedded names, and lookup expectations in the iconv CCS layer.

## Integration points
The header binds encoding-level names to CCS-level table identities. It supports generated per-table descriptors that need a canonical `name` field in `iconv_ccs_t`, and it aligns built-in descriptors with external binary table names listed in `binary/Makefile.inc`. For compound encodings, it supplies names for component CCS tables that are not standalone public encoding names, allowing EUC-JP, EUC-KR, and EUC-TW code to refer to the correct underlying plane or standard.

## Risks
Name drift is the primary risk. If a macro value differs from descriptor names, external `.cct` metadata, or lookup strings, runtime table resolution can fail even though code and data are present. Aliasing to `ICONV_ENCODING_*` reduces duplication for simple encodings but makes this header dependent on `encnames.h` spelling. Literal component names need special care because they have no public encoding macro to keep them synchronized automatically.

## Test/build signals
Compile signals include successful inclusion after `encnames.h` changes and no missing `ICONV_ENCODING_*` macros. Runtime lookup signals include successful resolution of both direct encodings, such as `iso-8859-1` or Windows code pages, and component CCS names used by compound encodings, such as JIS X 0208 for EUC-JP, KS X 1001 for EUC-KR, and CNS 11643 planes for EUC-TW. External-table tests should confirm that `.cct` names and these macros refer to the same CCS identities.
