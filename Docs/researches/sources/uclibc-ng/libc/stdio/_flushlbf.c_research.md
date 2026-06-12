# Research: sources/uclibc-ng/libc/stdio/_flushlbf.c

## Purpose
Implements Solaris/GNU `_flushlbf`, flushing all line-buffered writing streams.

## Important APIs/Data Structures
`_flushlbf(void)` expands to `__STDIO_FLUSH_LBF_STREAMS`.

## Control Flow
There is no local loop; the macro either calls the open-list flush path or becomes a no-op based on configuration.

## Dependencies
Depends on `_stdio.h` and `<stdio_ext.h>`.

## Integration Points
Used by input paths that must flush line-buffered output before reading from interactive streams.

## Risks
If the open-list feature is disabled, this becomes a no-op, affecting interactive prompt visibility.

## Test/Build Signals
Tests should verify line-buffered stdout flushes before input in buffered/open-list builds.
