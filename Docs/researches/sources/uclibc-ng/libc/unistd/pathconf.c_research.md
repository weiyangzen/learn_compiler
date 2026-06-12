# Research: sources/uclibc-ng/libc/unistd/pathconf.c

## Purpose

Implements path-based POSIX limit queries for filesystem objects.

## Important APIs/Data Structures

Handles `_PC_*` names using constants, `stat`, `statfs`, filesystem magic checks, and `__libc_statfs`; rejects empty paths with `ENOENT`.

## Control Flow

The function validates path non-empty, switches on `name`, returns constants where possible, queries filesystem metadata for variable limits, and sets `EINVAL` for unknown names.

## Dependencies

Depends on `<errno.h>`, `<stddef.h>`, `<unistd.h>`, `<limits.h>`, `<fcntl.h>`, `<sys/stat.h>`, and `<sys/statfs.h>`.

## Integration Points

Integrated with applications querying path-specific limits and with `fpathconf.c` as the fd-oriented counterpart.

## Risks

As with `fpathconf`, POSIX `-1` without errno can mean indeterminate; path lookup errors and filesystem-specific limits must be distinguished.

## Test/Build Signals

Signals are tests for empty path, invalid names, regular files, directories, pipes/fifos where applicable, and known limit constants.
