# Research: sources/newlib-cygwin/newlib/libc/string/strndup_r.c

## Purpose
Reentrant bounded string duplication.

## Important APIs/Data Structures
Primary symbol(s): `_strndup_r`. Included interfaces: `reent.h`, `stdlib.h`, `string.h`.

## Control Flow
It uses `strnlen`, allocates `len + 1`, copies the bounded bytes, and appends a NUL terminator.

## Dependencies
Depends only on interfaces visible from its includes (`reent.h`, `stdlib.h`, `string.h`). Reentrancy storage is accessed through newlib `_reent` hooks.

## Integration Points
Integrated as a standard or extension string API exported by newlib and, for some files, listed in `Makefile.inc` EL/IX conditionals and chew documentation outputs.

## Risks
Risks concentrate around NUL-termination, bounded length accounting, signed-character handling, locale/case behavior, and exact compatibility with BSD/GNU/POSIX variants.

## Test/Build Signals
Exercise empty strings, one-character strings, embedded limits, truncation or token state where relevant, case/locale behavior where relevant, and extension-specific edge cases.

## Source Notes
This report is based only on `sources/newlib-cygwin/newlib/libc/string/strndup_r.c` from work item `group_006663`. The source has 26 line(s); extracted symbols: `_strndup_r`.
