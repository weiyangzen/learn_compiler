# Research: sources/newlib-cygwin/newlib/libc/include/cpio.h

## Purpose
This header defines POSIX symbolic constants for the `c_mode` field of cpio archive entries.

## Important APIs/data structures
It provides permission bits `C_IRUSR`, `C_IWUSR`, `C_IXUSR`, group/other equivalents, special mode bits `C_ISUID`, `C_ISGID`, `C_ISVTX`, file type bits such as `C_ISDIR`, `C_ISREG`, `C_ISLNK`, and archive magic string `MAGIC`.

## Control flow
There is no runtime flow. Consumers compare or compose octal mode constants while reading or writing cpio archives.

## Dependencies
The header has no includes.

## Integration points
Archive tools and POSIX compatibility code include this file for cpio metadata constants.

## Risks
The constants describe archive encoding bits, not necessarily every target's native `st_mode` definitions. Conflating them with platform mode flags can create portability bugs.

## Test/build signals
Tests should verify cpio readers and writers preserve file type and permission bits and recognize the `070707` magic.
