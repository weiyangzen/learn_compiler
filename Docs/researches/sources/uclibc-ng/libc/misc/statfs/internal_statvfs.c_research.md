# Research: sources/uclibc-ng/libc/misc/statfs/internal_statvfs.c

## Purpose

`internal_statvfs.c` is an include-only code fragment that maps an already-populated `fsbuf` and `st` context into a `struct statvfs` or `struct statvfs64` output buffer.

## Important APIs and Data Structures

Important data structures are `buf`, `fsbuf`, `struct stat st`, `struct mntent`, `and the caller-provided STAT(st) macro. It fills f_bsize`, `f_frsize`, `block counts`, `file counts`, `f_fsid`, `f_namemax`, `spare fields`, `f_favail`, `and f_flag bits such as ST_RDONLY`, `ST_NOSUID`, and GNU mount flags.

## Control Flow

The fragment copies size/count fields from `fsbuf`, derives `f_fsid`, zeros spare storage, defaults `f_favail` to `f_ffree`, then tries to determine mount flags. If kernel `f_flags` are not valid or not available, it stats the target, opens `/proc/mounts` or `_PATH_MOUNTED`, scans entries with `getmntent_r`, matches by device number, parses comma-separated mount options with `strsep`, and restores saved `errno`. If statfs flags are valid, it uses those after clearing `ST_VALID`.

## Dependencies

It depends on its includer defining `STAT(st) and local variables buf`, `fsbuf`, `and st. It also depends on mount-table APIs`, `stat`, `setmntent`, `getmntent_r`, `endmntent`, `strcmp`, `strsep`, and optional structure/feature macros.

## Integration Points

The fragment is included by `statvfs.c`, `fstatvfs.c`, `statvfs64.c`, `and fstatvfs64.c`, letting path-based and fd-based variants share the same field mapping and mount-flag parsing.

## Risks

Because this is a code fragment rather than a function, it is sensitive to the includer's local names and macro definitions. Mount flag detection can be stale, racy, or namespace-dependent, and the fixed 1024-byte mount-entry buffer may truncate unusual entries.

## Test/Build Signals

Build signals are successful compilation from all four includers. Tests should verify block fields, name length, flag detection from read-only/nosuid mounts, behavior without `/proc/mounts`, and preservation of `errno` after successful flag scanning.
