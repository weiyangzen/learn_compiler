# Research: sources/uclibc-ng/extra/locale/gen_locale.c

## Purpose
This host tool reads the enabled locale list and emits `locale_tables.h`, containing compact lookup tables for locale names and common locale categories: ctype, numeric, monetary, time, and messages. It samples the host libc via `setlocale` and `nl_langinfo`.

## Important APIs/Data Structures
`locale_entry` records each generated locale name, codeset choices, at-modifier mapping, glibc locale name, and row indexes for generated categories. Global arrays hold locale records, glibc names, at-modifier strings, and per-category unique row tables.

Important functions include `read_at_mappings`, `read_enable_disable`, `read_locale_list`, `find_codeset_num`, `find_at_string_num`, `do_locale_names`, `do_lc_time`, `do_lc_numeric`, `do_lc_monetary`, `do_lc_messages`, `do_lc_ctype`, `dump_table8`, `dump_table8c`, `dump_table16`, `addstring`, `and addblock`.

## Control Flow
`main parses -o`, `-v`, `and one input file`, `defaults output to locale_tables.h`, `reads mapping/default/locale records from locales.txt`, `sorts non-C locales`, `then emits each category. Each do_lc_* function loops over enabled locales`, `calls setlocale(LC_ALL`, `glibc_name)`, `reads selected nl_langinfo` items, deduplicates strings into a shared byte pool, deduplicates rows, and dumps data, row, item-offset, and item-index arrays.

`do_locale_names` emits locale-name metadata, 5-byte locale identifiers, at-modifier strings, and category count/width macros used by later generators.

## Dependencies
The file depends on host `<locale.h>`, `<langinfo.h>`, `<nl_types.h>`, `generated c8tables.h for codeset metadata`, `and GNU/libc-specific nl_langinfo constants such as _NL_CTYPE_OUTDIGIT*_MB. It is fed by locales.txt`, `which is generated or copied by Makefile.in`.

## Integration Points
`Makefile.in` runs `gen_locale -o locale_tables.h locales.txt`. `gen_collate` uses `COL_IDX_` names from the generated table to decide which collation files to process. `gen_ldc` includes `locale_tables.h` and embeds its arrays in `locale_data.c`.

## Risks
Generated data depends on the host's installed locales and libc behavior. Fixed-size arrays cap locale count, strings, unique rows, and item counts. Missing host locales are logged in verbose mode but can still produce fallback/default data. Some `nl_langinfo` items are GNU-specific and can limit portability.

## Test/Build Signals
Signals include successful generation of `locale_tables.h`, sensible `__LOCALE_DATA_NUM_LOCALES` and category length macros, no "too many" or range errors, and generated `COL_IDX_*` defines for non-C locales. Minimal-locale builds should produce only requested locales and UTF-8/8-bit defaults.
