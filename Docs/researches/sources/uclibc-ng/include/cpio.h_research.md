# Research: sources/uclibc-ng/include/cpio.h

## Purpose
This header defines constants for POSIX extended cpio archive headers.

## Important APIs/Data Structures
It defines `MAGIC as 070707`, `permission bits C_IRUSR through C_IXOTH`, `special mode bits C_ISUID`, `C_ISGID`, `C_ISVTX`, `and file type bits such as C_ISDIR`, `C_ISREG`, `C_ISLNK`, `and C_ISSOCK`.

## Control Flow
There is no runtime flow; consumers parse or generate cpio headers using these constants.

## Dependencies
It has no external includes.

## Integration Points
Archiving tools and initramfs/cpio manipulation code can include this for canonical cpio mode values.

## Risks
The header describes old octal text cpio format fields and does not provide parsing helpers. Consumers must handle ASCII octal field widths and trailer records themselves.

## Test/Build Signals
Compile checks should verify mode constants match expected octal values used in cpio archives.
