# Research: sources/newlib-cygwin/newlib/libc/string/strstr.c

## Purpose
Finds the first occurrence of a substring in a NUL-terminated string.

## Important APIs/Data Structures
Primary symbol(s): `strstr`, `strstr2`, `strstr3`, `strstr4`. Included interfaces: `string.h`, `limits.h`. Compile-time switches seen here: `PREFER_SIZE_OVER_SPEED`, `__OPTIMIZE_SIZE__`.

## Control Flow
Small/size builds use a simpler scan; speed builds use short-needle special cases and the Two-Way search implementation.

## Dependencies
Depends only on interfaces visible from its includes (`string.h`, `limits.h`). Conditional behavior is selected by `PREFER_SIZE_OVER_SPEED`, `__OPTIMIZE_SIZE__`.

## Integration Points
Integrated as a standard or extension string API exported by newlib and, for some files, listed in `Makefile.inc` EL/IX conditionals and chew documentation outputs.

## Risks
Risks concentrate around NUL-termination, bounded length accounting, signed-character handling, locale/case behavior, and exact compatibility with BSD/GNU/POSIX variants.

## Test/Build Signals
Exercise empty strings, one-character strings, embedded limits, truncation or token state where relevant, case/locale behavior where relevant, and extension-specific edge cases.

## Source Notes
This report is based only on `sources/newlib-cygwin/newlib/libc/string/strstr.c` from work item `group_006663`. The source has 204 line(s); extracted symbols: `strstr`, `strstr2`, `strstr3`, `strstr4`.
