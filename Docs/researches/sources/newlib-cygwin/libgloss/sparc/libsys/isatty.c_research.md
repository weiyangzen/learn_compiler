# Research: sources/newlib-cygwin/libgloss/sparc/libsys/isatty.c

## Purpose
This file provides a simple SPARC libsys `isatty` implementation based on `fstat` metadata.

## Important APIs/Data Structures
It exports `int isatty(int fd)` and uses a local `struct stat buf` plus `S_ISCHR`.

## Control Flow
The function calls `fstat(fd, &buf)`, returns 0 on failure, returns 1 if `buf.st_mode` identifies a character device, and otherwise returns 0.

## Dependencies
It includes `<sys/stat.h>` and depends on a working `fstat` syscall wrapper from libsys.

## Integration Points
Newlib stdio uses this to choose terminal behavior in libsys-hosted SPARC programs.

## Risks
If `fstat` is stubbed, missing, or returns incomplete mode bits, `isatty` will misclassify descriptors. It does not set errno itself.

## Test/Build Signals
Build signals are compilation against newlib stat definitions and link resolution for `fstat`. Runtime tests should compare behavior on terminal and non-terminal descriptors.
