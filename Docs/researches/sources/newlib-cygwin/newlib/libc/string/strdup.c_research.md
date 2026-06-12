# Research: sources/newlib-cygwin/newlib/libc/string/strdup.c

## Purpose
Allocates and returns a duplicate of a NUL-terminated string.

## Important APIs/Data Structures
Primary symbol(s): `strdup`. Included interfaces: `reent.h`, `stdlib.h`, `string.h`. Compile-time switches seen here: `_REENT_ONLY`.

## Control Flow
The public wrapper calls `_strdup_r` with the current reentrancy context when reentrant-only builds are not selected.

## Dependencies
Depends only on interfaces visible from its includes (`reent.h`, `stdlib.h`, `string.h`). Reentrancy storage is accessed through newlib `_reent` hooks. Conditional behavior is selected by `_REENT_ONLY`.

## Integration Points
Integrated as a standard or extension string API exported by newlib and, for some files, listed in `Makefile.inc` EL/IX conditionals and chew documentation outputs.

## Risks
Risks concentrate around NUL-termination, bounded length accounting, signed-character handling, locale/case behavior, and exact compatibility with BSD/GNU/POSIX variants.

## Test/Build Signals
Exercise empty strings, one-character strings, embedded limits, truncation or token state where relevant, case/locale behavior where relevant, and extension-specific edge cases.

## Source Notes
This report is based only on `sources/newlib-cygwin/newlib/libc/string/strdup.c` from work item `group_006663`. The source has 13 line(s); extracted symbols: `strdup`.
