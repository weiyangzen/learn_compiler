# Research: sources/uclibc-ng/extra/locale/gen_mmap.c

## Purpose
This host tool writes a binary `locale.mmap` file matching the `__locale_mmap_t` layout. The active build comments mark it unused, but it documents an alternate binary mmap-oriented serialization path for the generated locale tables.

## Important APIs/Data Structures
The central structure is `__locale_mmap_t from locale_mmap.h. Macros such as WRITE_COMMON_MMAP`, `WRITE_COMMON_MMIDX`, `WRITE_WC_DATA`, `WRITE_WC_I16_DATA`, `WRITE_C_DATA`, `and WRITE_C_U16_DATA seek to a field offset and write bytes from generated arrays. common_tbl_offsets` stores offsets for category row, item-offset, item-index, and data arrays.

## Control Flow
`main opens locale.mmap`, `writes zero bytes for sizeof(__locale_mmap_t)`, `then seeks to each field offset and writes the corresponding generated table data. It handles 8-bit ctype data`, `wide-char data`, `common category data for numeric/monetary/time/messages`, `codeset indexes`, `per-category index tables`, `category metadata`, `locale names`, `at-modifiers`, `lc_names`, and the codeset list.

## Dependencies
The file includes generated `c8tables.h`, `wctables.h`, `locale_tables.h`, `and locale_mmap.h. It relies on macros and array names that differ from the currently namespaced __LOCALE_DATA_* style in some active generators`, `which matches its unused status in Makefile.in`.

## Integration Points
Historically this would pair with `lmmtolso.c`: `gen_mmap` would create `locale.mmap`, then `lmmtolso` would convert the binary file into `locale_data.c`. The current `Makefile.in` states `lmmtolso.c/gen_mmap.c/tst-*.c not used`, and the active path uses `gen_ldc.c` directly.

## Risks
The code is layout-fragile and endian-sensitive because it writes raw object bytes for multi-byte fields. Several macro names appear stale relative to active generated headers. It omits ctype and collate common offsets in places and has TODO comments for collation. As an unused tool, it may lag behind structure changes.

## Test/Build Signals
If revived, useful signals would be successful compilation against current generated headers, creation of a `locale.mmap` with size exactly `sizeof(__locale_mmap_t)`, byte offsets matching `offsetof`, and successful conversion through `lmmtolso.c`. In the current build, the key signal is that clean rules remove `locale.mmap` but normal generation does not require it.
