# Research: sources/newlib-cygwin/newlib/libc/string/strtok_r.c

## Purpose
Reentrant string tokenizer core.

## Important APIs/Data Structures
Primary symbol(s): `__strtok_r`, `strtok_r`. Included interfaces: `string.h`.

## Control Flow
It skips leading delimiters, marks token endings by writing NUL, and stores continuation state in the caller-provided pointer.

## Dependencies
Depends only on interfaces visible from its includes (`string.h`).

## Integration Points
Integrated as a standard or extension string API exported by newlib and, for some files, listed in `Makefile.inc` EL/IX conditionals and chew documentation outputs.

## Risks
Risks concentrate around NUL-termination, bounded length accounting, signed-character handling, locale/case behavior, and exact compatibility with BSD/GNU/POSIX variants.

## Test/Build Signals
Exercise empty strings, one-character strings, embedded limits, truncation or token state where relevant, case/locale behavior where relevant, and extension-specific edge cases.

## Source Notes
This report is based only on `sources/newlib-cygwin/newlib/libc/string/strtok_r.c` from work item `group_006663`. The source has 97 line(s); extracted symbols: `__strtok_r`, `strtok_r`.
