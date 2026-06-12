# Research: sources/uclibc-ng/utils/msgfmt.c

## Purpose
Implements a compact `msgfmt` utility that parses gettext `.po` files and writes binary `.mo` message catalogs.

## Important APIs/Data Structures
- `.mo` layout is represented by `struct mo_hdr` and `struct strtbl` length/offset pairs.
- `struct callbackdata` tracks parser pass, accumulated counts/lengths, buffers, original string maps, and translation tables.
- `sysdep_transform()` expands `<PRIu32>`, `<PRIu64>`, and `<PRIuMAX>` placeholders into platform format variants.
- `process_line_callback()` consumes parsed PO entries from `poparser`.

## Control Flow
`process()` runs two parser passes over the input. The first pass counts entries and byte lengths; the second allocates buffers, captures msgid/context/plural/msgstr data, validates counts, sorts original strings, and writes the `.mo` header, original table, translation table, and string data. `main()` parses a subset of GNU `msgfmt` options, handles output selection, optional locale destination stub creation, and cleanup.

## Dependencies
Depends on `poparser.h`, `poparser.c`, `StringEscape.c` indirectly through parser unescaping, stdio/stdlib/string/assert, and qsort.

## Integration Points
Built when both uClibc libintl and libiconv support are enabled. Installed as `msgfmt` and used with gettext PO files produced by related tooling.

## Risks
Many malformed PO transitions call `abort()` in the parser. Allocation failures are mostly asserted rather than reported. Hash table generation is omitted (`hash_tbl_size` remains zero). Option compatibility is partial; many GNU options are accepted and ignored. The sysdep expansion logic assumes replacement strings are no longer than placeholders.

## Test/Build Signals
Tests should compile simple PO files, contexts, plurals, empty translations, fuzzy entries, charset conversion through `poparser`, sysdep placeholders, stdin/stdout behavior, `-o`, and invalid/mismatched msgid/msgstr counts.
