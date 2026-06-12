# Research: sources/uclibc-ng/include/locale.h

## Purpose
Defines standard locale categories, numeric/monetary locale data, global locale APIs, and optional per-thread xlocale APIs.

## Important APIs/Data Structures
Exports `LC_CTYPE`, `LC_NUMERIC`, `LC_TIME`, `LC_COLLATE`, `LC_MONETARY`, `LC_MESSAGES`, `LC_ALL`, `struct lconv`, `setlocale()`, `and localeconv(). With X/Open 2008 xlocale support`, `declares newlocale()`, `duplocale()`, `freelocale()`, `uselocale()`, `category masks`, `and LC_GLOBAL_LOCALE`.

## Control Flow
Feature gates decide whether ISO C99 international monetary fields use public or internal names and whether xlocale APIs are visible.

## Dependencies
Includes `<features.h>`, `<stddef.h> for NULL`, `bits/uClibc_locale.h`, `and conditionally <xlocale.h>`.

## Integration Points
Core dependency for ctype, stdio formatting, monetary formatting, message catalogs, `langinfo.h`, and `libintl.h`.

## Risks
`struct lconv` layout must remain standards-compatible across feature modes. Locale category values are assumed to start at zero and align with uClibc locale tables.

## Test/Build Signals
Compile/run tests should cover `setlocale(LC_ALL`, `"C")`, `localeconv()`, `and xlocale declarations only when __UCLIBC_HAS_XLOCALE__` is configured.
