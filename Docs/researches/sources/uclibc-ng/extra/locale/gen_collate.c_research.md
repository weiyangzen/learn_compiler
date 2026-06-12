# Research: sources/uclibc-ng/extra/locale/gen_collate.c

## Purpose
This host tool reads collation source files and generates `locale_collate.h`, a compact `uint16_t` collation table consumed by locale data generation. It groups requested locales by base locale, applies derived-locale reorder/override data, and emits base/derived metadata plus weight/rule/index arrays.

## Important APIs/Data Structures
Major data structures include `base_locale_t`, `der_locale_t`, `col_locale_t`, `section_t`, `weighted_item_t`, `weight_t`, `range_item_t`, `colitem_t`, `colelement_t`, `and linked-list nodes ll_item_t. Large static buffers store generated data: override_buffer`, `multistart_buffer`, `wcs2colidt_buffer`, `index2weight_buffer`, `index2ruleidx_buffer`, `weightstr_buffer`, `and ruletable_buffer`.

Important functions include `main`, `old_main`, `processfile`, `new_col_locale`, `parsing actions such as do_order_start`, `do_order_end`, `do_reorder_after`, `do_reorder_sections_after`, `do_copy`, `do_colsym`, `do_colele`, `do_script`, `and do_range`, `plus finalization/output helpers finalize_base`, `do_starter_lists`, `add_rule`, `add_range_rule`, `newopt`, `and dump_collate`.

## Control Flow
The public `main` receives an input collation directory and locale names, maps each requested locale through a dependency table, builds an argument sequence grouped by base/common subsets, and delegates to `old_main`. `old_main` parses each collation file, tracks base and derived locales, finalizes each base on `-f`, and writes `locale_collate.h`.

Parsing builds sections, weights, collating elements, ranges, and reorder data. `finalize_base assigns collation indexes`, `builds character-to-collation lookup tables`, `packs repeated tables through newopt`, `emits derived overrides and multi-starter data`, `and records array offsets. dump_collate writes metadata`, `COL_IDX_*` defines, and the packed buffers.

## Dependencies
The tool uses libc search-tree/hash APIs (`tsearch`, `twalk`, `hsearch)`, `GNU memmem`, `standard C libraries`, `and local collation input files under extra/locale/collation. It is invoked by Makefile.in after locale_tables.h exists`, `because requested collations are extracted from COL_IDX_` defines there.

## Integration Points
`Makefile.in` runs `gen_collate $(locale_DIR)/collation ... -o locale_collate.h`. `gen_ldc.c` includes `locale_collate.h` and copies `__locale_collate_tbl` into the final `__locale_mmap_t` layout. `locale_tables.h` determines which derived locales need collation indexes.

## Risks
The implementation relies on many fixed-size static buffers and asserts; large or unexpected locale data can overflow assumptions. Some locale-specific hacks are present for Japanese and Korean index handling. The parser is custom and sensitive to collation source syntax, reorder sections, and superset/subset flow. Host libc collation source availability is not enough; this tool consumes the bundled collation files.

## Test/Build Signals
Build signals include successful host compilation with GNU extensions, successful generation of `locale_collate.h`, nonzero `__lc_collate_data_LEN`, and expected `COL_IDX_*` defines for requested locales. Verbose mode reports base/derived counts, buffer sizes, and success. Failures commonly appear as missing locale dependency entries, parse errors, buffer-size assertions, or inability to open the output file.
