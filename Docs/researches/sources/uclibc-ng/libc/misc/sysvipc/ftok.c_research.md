# Research: sources/uclibc-ng/libc/misc/sysvipc/ftok.c

## Purpose

`ftok.c` implements `ftok`, generating a System V IPC key from a pathname and project identifier.

## Important APIs and Data Structures

Important API is `key_t ftok(const char *pathname, int proj_id)`. Important data is `struct stat64 st`, with low bits of inode, device, and project id combined into a `key_t`.

## Control Flow

The function calls `stat64` on the pathname. On failure it returns `(key_t)-1`. On success it forms the key as low 16 bits of `st_ino`, low 8 bits of `st_dev` shifted by 16, and low 8 bits of `proj_id` shifted by 24.

## Dependencies

It depends on `<sys/ipc.h>`, `<sys/stat.h>`, `_lfs_64.h`, `and the libc stat64` implementation.

## Integration Points

It integrates with all SysV IPC creation APIs (`msgget`, `semget`, `shmget) by producing conventional keys for callers that do not use IPC_PRIVATE`.

## Risks

The algorithm intentionally uses limited bits, so collisions are possible. Filesystem/device changes or nonpersistent inode behavior can change generated keys.

## Test/Build Signals

Build signals are successful linkage against `stat64`. Tests should cover nonexistent path failure, distinct `proj_id` values, and stable key generation for the same file.
