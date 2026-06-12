# Research: sources/uclibc-ng/include/mntent.h

## Purpose
Declares the mount-table entry interface for reading and writing fstab/mtab-style files.

## Important APIs/Data Structures
Defines `MNTTAB`, `MOUNTED`, `filesystem type strings (MNTTYPE_IGNORE`, `MNTTYPE_NFS`, `MNTTYPE_SWAP)`, `option strings (MNTOPT_RO`, `MNTOPT_RW`, `etc.)`, `and struct mntent. APIs include setmntent()`, `getmntent()`, `optional getmntent_r()`, `addmntent()`, `endmntent()`, `and hasmntopt()`.

## Control Flow
Declarations are mostly unconditional except the reentrant parser, which is guarded by `__USE_MISC`.

## Dependencies
Includes `<features.h>`, `<stdio.h> for FILE`, `and <paths.h>` for canonical mount file paths.

## Integration Points
Used by mount utilities and libc parsers interacting with `/etc/fstab` and mounted-filesystem state.

## Risks
`getmntent()` returns reused static storage, so callers must copy data or use `getmntent_r()`. Option parsing depends on comma-separated string conventions.

## Test/Build Signals
Compile tests should cover all functions under feature modes; runtime tests can parse a temporary mtab file with multiple options and verify `hasmntopt()`.
