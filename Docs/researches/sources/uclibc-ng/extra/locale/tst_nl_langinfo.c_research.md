# Research: sources/uclibc-ng/extra/locale/tst_nl_langinfo.c

## Purpose
This is a diagnostic test program for `setlocale` and `nl_langinfo`. It prints representative ctype, numeric, monetary, time, and messages locale data for the default locale or a locale name supplied on the command line.

## Important APIs/Data Structures
The program uses `setlocale(LC_ALL`, `locale_name) and many nl_langinfo item constants. Local macros DO_NL_I`, `DO_NL_S`, `and DO_NL_C format integer-like`, `string`, `and byte-valued locale entries. It manually walks semicolon-like string lists for ERA and ALT_DIGITS`, `and byte arrays for GROUPING and MON_GROUPING`.

## Control Flow
`main` validates that at most one locale argument is provided, calls `setlocale`, then prints sections in a fixed order. Optional `DO_EXTRA` blocks can print additional glibc/private `_NL_*` data, but they are compiled out for normal uClibc builds.

## Dependencies
It depends on `<locale.h>`, `<langinfo.h>`, `<nl_types.h>`, `and the libc locale implementation. The DO_EXTRA path depends on nonstandard _NL_*` identifiers and is disabled by default.

## Integration Points
The test complements `locale.c` and `categories.def` by exercising the same `nl_langinfo` item space directly. It is useful when validating generated locale data or locale archive changes.

## Risks
The byte-printing macro dereferences the pointer returned by `nl_langinfo` without checking for null. Output is diagnostic rather than TAP-like, so regressions require comparison against expected text or manual inspection.

## Test/Build Signals
A successful run exits `EXIT_SUCCESS` after printing locale values. Failure to set the requested locale prints `couldn't set locale ...` and exits nonzero. Build failures usually indicate missing locale item constants.
