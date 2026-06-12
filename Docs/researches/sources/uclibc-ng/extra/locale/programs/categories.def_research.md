# Research: sources/uclibc-ng/extra/locale/programs/categories.def

## Purpose
`categories.def` is an X-macro catalog of locale categories and their `nl_langinfo` items for the uClibc `locale` utility. It defines which LC_* categories and keywords can be printed, plus their value type and optional minimum/maximum cardinality metadata.

## Important APIs/Data Structures
The file exposes no functions directly. Its public shape is the repeated `DEFINE_CATEGORY(category`, `name`, `items`, `postload) and DEFINE_ELEMENT(item`, `keyword`, `status`, `value_type`, `min`, `max) contract consumed by C files that predefine these macros. Active categories include LC_CTYPE`, `LC_MONETARY`, `LC_NUMERIC`, `LC_TIME`, `and LC_MESSAGES; many glibc-compatible categories and wide-character elements are retained inside #if 0` blocks.

## Control Flow
There is no runtime flow. Inclusion flow is controlled by the including translation unit: `locale.c` includes this file once to emit per-category item arrays and again to initialize the category table.

## Dependencies
It depends on locale constants from `<locale.h>`, `<langinfo.h>`, `and uClibc private _NL_* identifiers being visible to the includer. NO_POSTLOAD defaults to NULL` if not already defined.

## Integration Points
`extra/locale/programs/locale.c` is the direct consumer. Locale data generation and `nl_langinfo` implementations must keep item IDs aligned with this catalog.

## Risks
Because this is macro data, syntax errors surface in includers and can be obscure. Re-enabling disabled glibc items without matching uClibc locale storage or `nl_langinfo` support would produce broken output or build failures.

## Test/Build Signals
Building `locale.c validates the X-macro syntax. Runtime signals include locale -k LC_TIME`, `locale -c decimal_point`, `and extra/locale/tst_nl_langinfo.c` output matching these item definitions.
