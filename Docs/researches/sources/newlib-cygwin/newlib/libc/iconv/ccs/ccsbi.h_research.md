# Research: sources/newlib-cygwin/newlib/libc/iconv/ccs/ccsbi.h

## Purpose
`ccsbi.h` is the generated built-in CCS enablement header. It maps enabled iconv encodings to the specific CCS table directions they require and declares the matching `iconv_ccs_t` descriptor objects for use by `ccsbi.c`.

## Important APIs/data structures
The file exposes compile-time macros rather than functions:

- `_ICONV_FROM_ENCODING_*` enables the encoding-to-UCS direction and causes an `ICONV_TO_UCS_CCS_*` macro to be defined for the required CCS table.
- `_ICONV_TO_ENCODING_*` enables the UCS-to-encoding direction and causes an `ICONV_FROM_UCS_CCS_*` macro to be defined.
- Multi-table encodings map to several CCS tables. For example, EUC-TW enables CNS 11643 planes 1, 2, and 14; EUC-JP enables JIS X 0201, JIS X 0208, and JIS X 0212; EUC-KR enables KS X 1001.
- For each enabled CCS, the header declares `extern const iconv_ccs_t _iconv_ccs_<name>;`.

All built-in enablement and declarations are skipped under `_ICONV_ENABLE_EXTERNAL_CCS`, allowing the external-table path to avoid linking built-in CCS descriptors.

## Control flow
The header first includes Newlib and CCS definitions, then enters an `#ifndef _ICONV_ENABLE_EXTERNAL_CCS` block. Inside that block, a long sequence of `#if defined(_ICONV_FROM_ENCODING_...)` and `#if defined(_ICONV_TO_ENCODING_...)` checks defines directional CCS macros. A second sequence uses those directional macros to emit extern declarations only for descriptors that will be referenced by the built-in registry.

## Dependencies
`ccsbi.h` includes `<newlib.h>`, `<_ansi.h>`, and `ccs.h`. It depends on encoding feature macros being defined by Newlib iconv configuration headers or build flags before inclusion. The declared descriptors must be provided by generated per-CCS table source files when the corresponding macros are enabled. It also coordinates with `ccsbi.c`, which uses the same macros to populate `_iconv_ccs[]`.

## Integration points
This header connects high-level encoding support switches to low-level CCS table availability. It is the bridge between encoding modules such as Big5, EUC-JP, EUC-KR, EUC-TW, ISO-8859, KOI8, Windows code pages, and DOS code pages, and the generated CCS table descriptors that implement actual Unicode mapping data. The `_ICONV_ENABLE_EXTERNAL_CCS` guard integrates with external `.cct` table builds, where runtime loading replaces built-in descriptor linkage.

## Risks
The macro map has to be exact: a missing table for a compound encoding can produce partial conversion support, while an extra table can increase code size. Direction names are easy to confuse because "from encoding" maps to `TO_UCS` CCS data, while "to encoding" maps to `FROM_UCS` CCS data. Since this file is generated, hand changes can be lost and may diverge from `ccsbi.c`. External CCS configurations skip all declarations, so code that assumes built-in descriptors are always available will fail under that mode.

## Test/build signals
Preprocessor inspection should show the expected `ICONV_TO_UCS_CCS_*` and `ICONV_FROM_UCS_CCS_*` macros for each selected `_ICONV_*_ENCODING_*` option. Compilation of `ccsbi.c` verifies that extern declarations and array entries agree. Link tests across minimal, full, and external-CCS configurations verify that only needed `_iconv_ccs_*` descriptors are required and that `_ICONV_ENABLE_EXTERNAL_CCS` does not pull built-in CCS tables into the binary.
