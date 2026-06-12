# Research: sources/uclibc-ng/libc/sysdeps/linux/xtensa/bits/stat.h

## Purpose

Defines public Xtensa `struct stat`/`stat64` layouts and file type/mode macros.

## Important APIs/Data Structures

Provides version constants, timestamp aliases, `struct stat`, `struct stat64`, `_STATBUF_*` feature markers, `__S_IF*` file type bits, permission bits, and `S_TYPEIS*` macros.

## Control Flow

No runtime flow exists; applications and libc wrappers compile against these layouts and constants.

## Dependencies

Depends on Linux Xtensa stat ABI, uClibc type definitions, and feature-test macro visibility.

## Integration Points

Integrated with `<sys/stat.h>`, stat-family wrappers, file type tests, and mknod/mode handling.

## Risks

Layout and macro value mismatches cause incorrect file metadata or mode tests while keeping source compatible.

## Test/Build Signals

Signals are stat header ABI checks and runtime tests against regular files, directories, symlinks, fifos, and devices.
