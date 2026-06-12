# Research: sources/newlib-cygwin/newlib/libc/string/strcpy.c

## Purpose
Copies a NUL-terminated string to the destination.

## Important APIs/Data Structures
Primary symbol(s): `strcpy`. Included interfaces: `string.h`, `limits.h`, `local.h`. Compile-time switches seen here: `PREFER_SIZE_OVER_SPEED`, `__OPTIMIZE_SIZE__`.

## Control Flow
Optimized builds use word copying and `DETECT_NULL` to copy chunks until the terminator-containing word is found.

## Dependencies
Depends only on interfaces visible from its includes (`string.h`, `limits.h`, `local.h`). The private `local.h` macros provide alignment, block-size, and byte-detection helpers for optimized loops. Conditional behavior is selected by `PREFER_SIZE_OVER_SPEED`, `__OPTIMIZE_SIZE__`.

## Integration Points
Integrated as a standard or extension string API exported by newlib and, for some files, listed in `Makefile.inc` EL/IX conditionals and chew documentation outputs.

## Risks
Risks concentrate around NUL-termination, bounded length accounting, signed-character handling, locale/case behavior, and exact compatibility with BSD/GNU/POSIX variants.

## Test/Build Signals
Exercise empty strings, one-character strings, embedded limits, truncation or token state where relevant, case/locale behavior where relevant, and extension-specific edge cases.

## Source Notes
This report is based only on `sources/newlib-cygwin/newlib/libc/string/strcpy.c` from work item `group_006663`. The source has 74 line(s); extracted symbols: `strcpy`.
