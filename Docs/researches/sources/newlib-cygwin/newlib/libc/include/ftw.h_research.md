# Research: sources/newlib-cygwin/newlib/libc/include/ftw.h

## Purpose
This header declares file tree walk APIs `ftw` and `nftw` plus the callback flags used to classify visited filesystem entries.

## Important APIs/data structures
It defines visit-type constants `FTW_F`, `FTW_D`, `FTW_DNR`, `FTW_DP`, `FTW_NS`, `FTW_SL`, and `FTW_SLN`; traversal flags `FTW_PHYS`, `FTW_MOUNT`, `FTW_DEPTH`, and `FTW_CHDIR`; and `struct FTW` with `base` and `level` fields. It declares `ftw` and `nftw`.

## Control flow
There is no header runtime flow. Implementations call user callbacks while traversing directory trees, passing constants from this header.

## Dependencies
It includes `sys/features.h` and `sys/stat.h`, and uses C++ linkage guards.

## Integration points
Filesystem utilities and POSIX applications use these declarations for recursive traversal. Implementations rely on directory and stat APIs.

## Risks
Traversal behavior around symlinks, mount boundaries, and callback errors is flag-sensitive. `FTW_CHDIR` can surprise callers by changing process working directory during traversal.

## Test/build signals
Tests should traverse nested directories, unreadable directories, symlinks, depth-first mode, physical mode, and callback abort handling.
