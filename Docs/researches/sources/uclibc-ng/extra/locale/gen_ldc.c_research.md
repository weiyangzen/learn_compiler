# Research: sources/uclibc-ng/extra/locale/gen_ldc.c

## Purpose
This host generator emits `locale_data.c`, the static C representation of uClibc locale data. It includes previously generated table headers, serializes them into an initializer for `__locale_mmap_t`, and exposes `__locale_mmap` as a pointer to that static object.

## Important APIs/Data Structures
The key data structure is `__locale_mmap_t from locale_mmap.h. The file defines output helpers out_uc`, `out_u16`, `out_i16`, `out_i32`, `and out_size_t for formatted array initializer emission. common_tbl_offsets is computed with offsetof` for common locale categories.

Inputs are arrays and macros from `c8tables.h`, `wctables.h`, `locale_collate.h`, `locale_tables.h`, `lt_defines.h`, `and locale_mmap.h`.

## Control Flow
`main` chooses `locale_data.c` or the single command-line output path, opens it, writes include directives, and begins a `static const __locale_mmap_t locale_mmap` initializer. It then emits fields in the same order as `locale_mmap.h`: optional magic, 8-bit ctype tables, wide ctype tables, category data, codeset arrays, category index tables, collation data, common offset metadata, locale name tables, and codeset lists. It finishes by writing `const __locale_mmap_t *__locale_mmap = &locale_mmap`.

## Dependencies
`gen_ldc.c must be compiled after generated headers exist. Makefile.in declares dependencies on c8tables.h`, `wctables.h`, `locale_tables.h`, `locale_collate.h`, `and config headers. It also depends on compile-time feature macros such as __WCHAR_ENABLED and __CTYPE_HAS_8_BIT_LOCALES`.

## Integration Points
This is the final generator in the active locale pipeline. `Makefile.in` invokes it to produce `$(locale_OUT)/locale_data.c`, which is then compiled into `locale_data.o` and linked into libc when locale support is enabled. Its output layout must match `locale_mmap.h` and the runtime locale readers.

## Risks
The emitted initializer order must exactly match `__locale_mmap_t`; field drift breaks runtime lookups. The code assumes generated macros and arrays are present and consistent. It writes C source text rather than binary data, so formatting bugs or missing includes surface as later compile errors. It unconditionally enforces wide-char availability in the generated source.

## Test/Build Signals
Signals include successful compilation of `gen_ldc`, successful creation of `locale_data.c`, compilation of that generated source, and link success for `locale_data.o`. A useful sanity check is that generated array lengths match `*_LEN` macros and `lc_common_tbl_offsets` points to the expected fields.
