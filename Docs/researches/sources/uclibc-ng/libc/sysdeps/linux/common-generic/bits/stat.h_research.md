# Research: sources/uclibc-ng/libc/sysdeps/linux/common-generic/bits/stat.h

## Purpose
Defines the common-generic Linux `struct stat` and optional `struct stat64` layouts used by `<sys/stat.h>`, plus stat version constants, file-type bits, permission bits, and `UTIME_*` constants.

## Important APIs/Data Structures
Primary data structures are `struct stat and struct stat64. Important macros include _STAT_VER_*`, `_MKNOD_VER_*`, `_STATBUF_ST_BLKSIZE`, `_STATBUF_ST_RDEV`, `_STATBUF_ST_NSEC`, `__S_IF*`, `__S_TYPEIS*`, `__S_ISUID`, `__S_IREAD`, `and UTIME_NOW/UTIME_OMIT under __USE_ATFILE`.

## Control Flow
There is no executable flow; preprocessing selects timestamp field names and `st_size` type by feature-test macros and `__WORDSIZE`, and exposes `stat64` only with `__USE_LARGEFILE64`.

## Dependencies
Requires inclusion through `<sys/stat.h> and includes bits/align64bit.h`, `bits/wordsize.h`, `and <endian.h>` for alignment, word-size, and byte-order ABI decisions.

## Integration Points
Feeds every libc API that returns stat buffers, including `stat`, `fstat`, `lstat`, `fstatat`, large-file variants, and xstat conversion paths. The exact layout is a user-visible ABI contract.

## Risks
Any field reorder, padding change, timestamp macro change, or large-file conditional mismatch can break binary compatibility or cause incorrect kernel/libc stat translations on 32-bit targets.

## Test/Build Signals
Validation is primarily compile- and ABI-oriented: build `<sys/stat.h> consumers under 32-bit`, `64-bit`, `__USE_MISC`, `__USE_XOPEN2K8`, and large-file configurations; runtime stat-family tests should verify file type, size, block, and nanosecond timestamp fields.

