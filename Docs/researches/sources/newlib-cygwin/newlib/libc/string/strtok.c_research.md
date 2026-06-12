# Research: sources/newlib-cygwin/newlib/libc/string/strtok.c

## Purpose
Non-reentrant string tokenizer preserving state in libc reentrancy storage.

## Important APIs/Data Structures
Primary symbol(s): `strtok`. Included interfaces: `string.h`, `stdlib.h`, `_ansi.h`, `reent.h`. Compile-time switches seen here: `_REENT_ONLY`, `_REENT_THREAD_LOCAL`.

## Control Flow
It calls `__strtok_r` with the current thread/reent last-token pointer.

## Dependencies
Depends only on interfaces visible from its includes (`string.h`, `stdlib.h`, `_ansi.h`, `reent.h`). Reentrancy storage is accessed through newlib `_reent` hooks. Conditional behavior is selected by `_REENT_ONLY`, `_REENT_THREAD_LOCAL`.

## Integration Points
Integrated as a standard or extension string API exported by newlib and, for some files, listed in `Makefile.inc` EL/IX conditionals and chew documentation outputs.

## Risks
Risks concentrate around NUL-termination, bounded length accounting, signed-character handling, locale/case behavior, and exact compatibility with BSD/GNU/POSIX variants.

## Test/Build Signals
Exercise empty strings, one-character strings, embedded limits, truncation or token state where relevant, case/locale behavior where relevant, and extension-specific edge cases.

## Source Notes
This report is based only on `sources/newlib-cygwin/newlib/libc/string/strtok.c` from work item `group_006663`. The source has 94 line(s); extracted symbols: `strtok`.
