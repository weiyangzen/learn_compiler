# Research: sources/uclibc-ng/libc/misc/dirent/dirstream.h

## Purpose

`dirstream.h` defines uClibc-ng's internal `struct __dirstream`, the concrete layout behind `DIR` for directory iteration.

## Important APIs/Data Structures

- Data structure fields: `dd_fd`, `dd_nextloc`, `dd_size`, `dd_buf`, `dd_nextoff`, `dd_max`, `and dd_lock`.
- Synchronization: `__UCLIBC_MUTEX(dd_lock)`.
- Include guard: `_DIRSTREAM_H`.

## Control Flow

The header has no runtime flow. It includes feature and type definitions, declares the stream fields used by dirent implementations, and is included by files that allocate, read, seek, tell, or close directory streams.

## Dependencies

It depends on `<features.h>`, `<sys/types.h>`, `and <bits/uClibc_mutex.h>`.

## Integration Points

It is the common integration point for `opendir`, `readdir`, `closedir`, `seekdir`, `telldir`, sorting helpers that need alias macros, and 64-bit wrapper sources.

## Risks

Any layout change affects ABI expectations between all dirent implementation files. Locking and buffer-offset fields must remain consistent with `getdents` record traversal.

## Test/Build Signals

Build signals are successful compilation of all dirent sources against the same layout. Runtime tests should exercise open, read, seek, rewind, tell, and close sequences.
