# Research: sources/newlib-cygwin/newlib/libc/include/langinfo.h

## Purpose
This header declares locale information item identifiers and `nl_langinfo` accessors.

## Important APIs/data structures
It typedefs `nl_item` through `__nl_item` and defines an enum of POSIX/BSD/GNU locale items, including `CODESET`, date/time formats, day/month names, era data, numeric separators, yes/no expressions, currency strings, and extended locale entries under `__HAVE_LOCALE_INFO_EXTENDED__`. It declares `nl_langinfo` and POSIX locale-specific `nl_langinfo_l`.

## Control flow
There is no runtime flow. Feature macros determine which item identifiers are available and preserve stable numeric positions for compatibility.

## Dependencies
It includes `sys/cdefs.h`, `sys/_types.h`, and conditionally `sys/_locale.h`.

## Integration points
Locale implementations use these item IDs to index locale data. Applications query names, formatting strings, and codeset information through `nl_langinfo`.

## Risks
Enum value stability is an ABI concern; comments warn to append extended entries only in the designated area. Incorrect item ordering can break locale data indexing.

## Test/build signals
Tests should query standard items in the C locale and installed locales, verify `CODESET`, and compile with extended locale feature macros enabled.
