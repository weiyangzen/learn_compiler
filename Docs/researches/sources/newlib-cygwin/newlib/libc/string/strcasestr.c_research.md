# Research: sources/newlib-cygwin/newlib/libc/string/strcasestr.c

## Purpose
Finds a substring without case sensitivity.

## Important APIs/Data Structures
Primary symbol(s): `strcasestr`. Included interfaces: `sys/cdefs.h`, `ctype.h`, `string.h`, `strings.h`. Compile-time switches seen here: `PREFER_SIZE_OVER_SPEED`, `__OPTIMIZE_SIZE__`.

## Control Flow
Small/size builds use a simple `tolower` plus `strncasecmp` scan; speed builds instantiate `str-two-way.h` with canonicalized bytes.

## Dependencies
Depends only on interfaces visible from its includes (`sys/cdefs.h`, `ctype.h`, `string.h`, `strings.h`). Character case/classification helpers are part of the observable behavior. Conditional behavior is selected by `PREFER_SIZE_OVER_SPEED`, `__OPTIMIZE_SIZE__`.

## Integration Points
Integrated as a standard or extension string API exported by newlib and, for some files, listed in `Makefile.inc` EL/IX conditionals and chew documentation outputs.

## Risks
Risks concentrate around NUL-termination, bounded length accounting, signed-character handling, locale/case behavior, and exact compatibility with BSD/GNU/POSIX variants.

## Test/Build Signals
Exercise empty strings, one-character strings, embedded limits, truncation or token state where relevant, case/locale behavior where relevant, and extension-specific edge cases.

## Source Notes
This report is based only on `sources/newlib-cygwin/newlib/libc/string/strcasestr.c` from work item `group_006663`. The source has 146 line(s); extracted symbols: `strcasestr`.
