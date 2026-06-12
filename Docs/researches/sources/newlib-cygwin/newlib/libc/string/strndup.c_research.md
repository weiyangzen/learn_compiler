# Research: sources/newlib-cygwin/newlib/libc/string/strndup.c

## Purpose
Allocates a duplicate of at most `n` bytes from a string.

## Important APIs/Data Structures
Primary symbol(s): `strndup`. Included interfaces: `_ansi.h`, `reent.h`, `stdlib.h`, `string.h`. Compile-time switches seen here: `_REENT_ONLY`.

## Control Flow
The public wrapper calls `_strndup_r` with `_REENT` when available.

## Dependencies
Depends only on interfaces visible from its includes (`_ansi.h`, `reent.h`, `stdlib.h`, `string.h`). Reentrancy storage is accessed through newlib `_reent` hooks. Conditional behavior is selected by `_REENT_ONLY`.

## Integration Points
Integrated as a standard or extension string API exported by newlib and, for some files, listed in `Makefile.inc` EL/IX conditionals and chew documentation outputs.

## Risks
Risks concentrate around NUL-termination, bounded length accounting, signed-character handling, locale/case behavior, and exact compatibility with BSD/GNU/POSIX variants.

## Test/Build Signals
Exercise empty strings, one-character strings, embedded limits, truncation or token state where relevant, case/locale behavior where relevant, and extension-specific edge cases.

## Source Notes
This report is based only on `sources/newlib-cygwin/newlib/libc/string/strndup.c` from work item `group_006663`. The source has 15 line(s); extracted symbols: `strndup`.
