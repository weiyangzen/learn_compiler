# Research: sources/uclibc-ng/extra/locale/locale_mmap.h

## Purpose
This header defines the memory layout for generated uClibc locale data. `gen_ldc.c` initializes this layout statically, and runtime locale code can access it through the external `__locale_mmap` pointer.

## Important APIs/Data Structures
The key type is `__locale_mmap_t`. It conditionally contains magic bytes, 8-bit ctype tables, wide-character ctype tables, category data arrays for ctype/numeric/monetary/time/messages, codeset metadata, row and item-index arrays for common categories, collation data, table offset metadata, locale names, at-modifier strings, category names, and codeset lists.

Macros `__PASTE2`, `__PASTE3`, `__LOCALE_DATA_COMMON_MMAP`, `and __LOCALE_DATA_COMMON_MMIDX generate field names and lengths from category names. Wide-character table-length macros derive total lengths from generated wctables.h` pieces.

## Control Flow
This is a declarative layout file rather than executable logic. Its preprocessor flow enables `__WCHAR_ENABLED` if absent, conditionally includes 8-bit and locale-name fields based on generated macros, and defines the final struct fields in the order expected by generators.

## Dependencies
The header expects generated macros from `c8tables.h`, `wctables.h`, `locale_tables.h`, `locale_collate.h`, `and lt_defines.h to be visible before or alongside it. It uses fixed-width types and size_t`, `so including C files provide <stdint.h> and <stddef.h>`.

## Integration Points
`gen_ldc.c` includes this header to emit `locale_data.c` in the correct field order. `gen_mmap.c` uses `offsetof(__locale_mmap_t, ...)` to write binary fields. `lmmtolso.c` emits a union containing this type. Runtime code links against `extern const __locale_mmap_t *__locale_mmap`.

## Risks
The structure is an ABI-like contract between generators and runtime readers. Reordering, adding, or conditionally changing fields requires synchronized updates to every generator and consumer. Some comments note TODOs around wide-character enablement and codeset list sizing. Padding and `size_t` width matter for binary mmap-style generation.

## Test/Build Signals
Signals include successful compilation of generated `locale_data.c`, valid `offsetof` calculations in generators, array lengths matching generated macros, and runtime locale lookups resolving categories, names, codesets, and collation data through `__locale_mmap`.
