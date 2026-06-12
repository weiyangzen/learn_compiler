# Research: sources/uclibc-ng/libc/sysdeps/linux/common-generic/bits/dirent.h

## Purpose
Defines common-generic private libc `<bits/...>` ABI constants, types, or inline helpers for `dirent`, matching Linux kernel and compiler expectations for this architecture.

## Important APIs / Data Structures
Data structures: `dirent`, `dirent64. Key macros/constants: d_fileno`, `_DIRENT_HAVE_D_RECLEN`, `_DIRENT_HAVE_D_OFF`, `_DIRENT_HAVE_D_TYPE`.

## Control Flow
There is no runtime branch flow; preprocessing selects constants and type layouts, and consumers compile those definitions into syscall wrappers, debuggers, signal code, or application-visible ABI structures.

## Dependencies
Includes: `bits/align64bit.h`, `endian.h`.

## Integration Points
Included indirectly by public libc headers such as `<fcntl.h>`, `<sys/syscall.h>`, `<setjmp.h>`, or other architecture wrappers; applications usually consume it through those public headers.

## Risks
Header constants and structure padding are ABI contracts; changing them can break binary compatibility even if C compilation still succeeds.

## Test / Build Signals
Build signal: compile or assemble this file as part of a uClibc-ng `common-generic` target build. Header signal: preprocess representative consumers and compare emitted structure sizes, offsets, and constants against the kernel ABI for the target. No source-local test harness is present in the listed file.
