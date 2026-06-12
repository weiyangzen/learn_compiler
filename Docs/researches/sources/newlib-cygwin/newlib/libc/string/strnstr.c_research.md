# Research: sources/newlib-cygwin/newlib/libc/string/strnstr.c

## Purpose
Finds a substring within a bounded haystack prefix.

## Important APIs/Data Structures
Primary symbol(s): `strnstr`. Included interfaces: `string.h`.

## Control Flow
It scans candidate starts only while the remaining bound can contain the needle.

## Dependencies
Depends only on interfaces visible from its includes (`string.h`).

## Integration Points
Integrated as a standard or extension string API exported by newlib and, for some files, listed in `Makefile.inc` EL/IX conditionals and chew documentation outputs.

## Risks
Risks concentrate around NUL-termination, bounded length accounting, signed-character handling, locale/case behavior, and exact compatibility with BSD/GNU/POSIX variants.

## Test/Build Signals
Exercise empty strings, one-character strings, embedded limits, truncation or token state where relevant, case/locale behavior where relevant, and extension-specific edge cases.

## Source Notes
This report is based only on `sources/newlib-cygwin/newlib/libc/string/strnstr.c` from work item `group_006663`. The source has 51 line(s); extracted symbols: `strnstr`.
