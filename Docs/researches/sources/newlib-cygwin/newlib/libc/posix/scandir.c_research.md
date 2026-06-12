# Research: sources/newlib-cygwin/newlib/libc/posix/scandir.c

## Purpose
Implements fallback `scandir` and `alphasort` for targets without a native `opendir` directory implementation.

## Important APIs/Data Structures
`scandir`, `alphasort`, `DIRSIZ`, `struct dirent **namelist`, caller-supplied selection and comparison callbacks.

## Control Flow
`scandir` opens the directory, optionally locks the `DIR`, allocates an expandable pointer array, copies selected `readdir` entries at minimum record size, sorts with `qsort` when a comparator is supplied, and cleans up every copied entry on failure. `alphasort` compares names with `strcoll`.

## Dependencies
`dirent.h`, `stdlib.h`, `string.h`, `sys/lock.h`, `opendir`, `readdir`, `closedir`, `malloc`, `reallocarray`, `qsort`, and optional `HAVE_DD_LOCK` locking.

## Integration Points
Exports POSIX directory enumeration helpers used by applications and by libc tests on configurations where `HAVE_OPENDIR` is absent.

## Risks
The success path calls `closedir` before the optional lock release, which is a sensitive lifetime ordering if `HAVE_DD_LOCK` is enabled. Entry-size calculations depend on whether `d_namlen` exists, and callers own every returned entry plus the vector.

## Test/Build Signals
Compiled only under `!HAVE_OPENDIR`; build signals include availability of `reallocarray`, `strcoll`, and `struct dirent` fields. Tests should cover selection filters, sort order, allocation failure cleanup, empty directories, and caller-side freeing.
