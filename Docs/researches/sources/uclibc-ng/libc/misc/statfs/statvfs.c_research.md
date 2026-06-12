# Research: sources/uclibc-ng/libc/misc/statfs/statvfs.c

## Purpose

`sources/uclibc-ng/libc/misc/statfs/statvfs.c` implements `statvfs`, the `pathname` variant of the POSIX filesystem statistics API.

## Important APIs and Data Structures

Important APIs and structures are `statvfs`, `struct statvfs`, `struct statfs fsbuf`, `struct stat st`, `and the STAT(st) macro bound to stat(file`, `st) before including internal_statvfs.c`.

## Control Flow

The function first gathers statfs data with `__libc_statfs(file, &fsbuf)`. On failure it returns `-1` immediately. It then includes `internal_statvfs.c`, which fills the output buffer and derives mount flags. Success is reported when the initial statfs/statvfs acquisition succeeded.

## Dependencies

It depends on `<sys/statvfs.h>`, `<sys/statfs.h>`, `<sys/stat.h>`, `mount-table headers`, `string helpers`, `and the include-only mapper in internal_statvfs.c`.

## Integration Points

This file is one of the concrete includers for `internal_statvfs.c` and exposes the fd/path plus 32/64-bit ABI variant selected by its filename.

## Risks

Risks include mismatched structure widths, incomplete field copying in fallback paths, and mount flag accuracy depending on `/proc/mounts` or `_PATH_MOUNTED` parsing.

## Test/Build Signals

Build signals are successful compilation of `statvfs` and tests comparing it with the corresponding statfs source on valid and invalid targets.
