# Research: sources/uclibc-ng/extra/locale/gen_wctype.c

## Purpose
This host generator emits `wctables.h`, the compact wide-character classification and case-conversion tables used by uClibc locale support. It derives data from the host libc's wide-character APIs for one successfully selected locale.

## Important APIs/Data Structures
`uldiff_entry stores upper/lower deltas`, `and table_data stores three-level compressed tables (ii`, `ti`, `ut) with shifts and lengths. Important functions are output_table`, `dump_table_data`, `newopt`, `nu_memcmp`, `and main`.

The generated output defines `__LOCALE_DATA_WC_TABLE_DOMAIN_MAX`, `__LOCALE_DATA_WCctype_*`, `__LOCALE_DATA_WCuplow_*`, `and __LOCALE_DATA_WCuplow_diff_*` macros and arrays.

## Control Flow
`main parses -v and locale names. For each locale`, `it tries setlocale(LC_CTYPE`, `locale); the first successful locale builds the tables. It classifies every code point in RANGE`, `packs ctype nibbles`, `records upper/lower delta classes`, `and performs paranoid checks comparing the encoded result back to isw*`, `towupper`, `towlower`, `and optional totitle`.

It searches for compact table shifts by repeatedly calling `newopt`, allocates the smallest representation, then verifies the generated tables against each additional locale argument. If any locale built successfully, it writes the table macros and arrays to stdout.

## Dependencies
The file depends on host `<wctype.h>`, `<wchar.h>`, `<locale.h>`, `_GNU_SOURCE`, `and include/bits/uClibc_charclass.h. The RANGE changes with target __WCHAR_MAX__`, so host compilation flags and target assumptions affect output.

## Integration Points
`Makefile.in builds gen_wctype and runs it with candidate locales from UCLIBC_BUILD_MINIMAL_LOCALES plus C`, `redirecting stdout to wctables.h. gen_ldc.c`, `gen_mmap.c`, `and locale_mmap.h` consume the resulting table macros and arrays.

## Risks
The generator is host-locale dependent and returns failure if no requested locale can build tables. Fixed-size arrays and `MAXTO` limit the number of unique upper/lower deltas. Verification prints through `verbose_msg`, so non-verbose mismatches may not be obvious unless return paths are triggered. Host libc differences can change generated data.

## Test/Build Signals
Signals include nonempty `wctables.h`, `generated WCctype`, `WCuplow`, `and WCuplow_diff` length macros, and successful verification for the candidate locale list. Verbose mode reports table shifts, lengths, type counts, and per-locale verification progress.
