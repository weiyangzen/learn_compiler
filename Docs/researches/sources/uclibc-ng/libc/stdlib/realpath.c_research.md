# Research: sources/uclibc-ng/libc/stdlib/realpath.c

## Purpose

`sources/uclibc-ng/libc/stdlib/realpath.c` implements canonical path resolution for `realpath`.

## Important APIs and Data Structures

Important APIs are `realpath`, `readlink`, `getcwd`, `stat/link checks`, `errno`, `PATH_MAX/MAXPATHLEN`, `and the MAX_READLINKS` loop guard.

## Control Flow

The implementation walks path components, resolves `.` and `..`, expands symlinks up to the maximum link count, handles absolute and relative inputs, and writes the canonical path to the caller buffer or allocated storage depending on API behavior.

## Dependencies

Direct dependencies: `<config.h>`, `<sys/types.h>`, `<unistd.h>`, `<stdio.h>`, `<string.h>`, `<limits.h>				/* for PATH_MAX */`, `<sys/param.h>			/* for MAXPATHLEN */`, `<errno.h>`

## Integration Points

It integrates with filesystem path normalization used by libc callers and build/runtime tools.

## Risks

Risks include symlink loops, path truncation, allocation behavior when the output buffer is null, and portability across systems without fixed `PATH_MAX`.

## Test and Build Signals

Signals are tests for relative paths, absolute paths, symlink chains, loops expecting `ELOOP`, missing components, and long paths.
