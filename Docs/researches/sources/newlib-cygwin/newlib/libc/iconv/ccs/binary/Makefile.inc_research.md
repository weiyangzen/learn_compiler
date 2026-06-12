# Research: sources/newlib-cygwin/newlib/libc/iconv/ccs/binary/Makefile.inc

## Purpose
`binary/Makefile.inc` contributes prebuilt external CCS conversion table files to the Newlib iconv build. It appends a fixed list of `.cct` binary table assets to `cct_DATA`, making the tables installable or distributable as data alongside the iconv character set conversion implementation.

## Important APIs/data structures
The only build-facing API is the make variable append:

- `cct_DATA += ...` adds binary CCS table files to the parent makefile's data-file collection.
- `%D%` is the automake include-fragment directory placeholder, so every listed path resolves relative to `newlib/libc/iconv/ccs/binary`.
- The data set covers ISO-8859 variants, Windows code pages, KOI8 variants, ISO-IR-111, Big5, DOS code pages, Japanese JIS planes, Korean KS X 1001, and CNS 11643 planes.

## Control flow
There is no procedural control flow in this fragment. When included by the surrounding generated or hand-written makefile, make expands `%D%`, appends all listed `.cct` files to `cct_DATA`, and later generic data-install rules decide whether and where these binary tables are installed.

## Dependencies
The fragment depends on the parent makefile defining the semantics of `cct_DATA` and `%D%`. Its entries must correspond to actual `.cct` files in the same binary-table directory and to the binary table format described by constants in `ccs.h`, such as external table header offsets and table-type markers.

## Integration points
This file is the build-side counterpart to the runtime external CCS table path. If Newlib is configured to use external CCS tables rather than built-in tables, these `.cct` assets provide the mapping data that runtime iconv code can load by name and direction. The names also align with CCS identifiers declared in `ccsnames.h` and with built-in table descriptors conditionally registered through `ccsbi.h` and `ccsbi.c`.

## Risks
Missing, renamed, or stale `.cct` paths will break data installation or leave an encoding unavailable in external-table configurations. The list has to remain synchronized with generated table metadata and supported encoding names; otherwise an encoding may be advertised by code but lack an external binary table. Because the file is declarative and compact, ordering mistakes are less likely to affect runtime behavior, but omissions are easy to miss until a specific encoding is requested.

## Test/build signals
A build configured for external CCS tables should include these files in `cct_DATA` and install the corresponding `.cct` assets. Useful signals are successful makefile generation, absence of "No rule to make target" or missing-install-file errors for listed `.cct` paths, and runtime iconv conversions that resolve external CCS tables for representative encodings such as `iso_8859_1`, `win_1252`, `big5`, `jis_x0208_1990`, and `ksx1001`.
