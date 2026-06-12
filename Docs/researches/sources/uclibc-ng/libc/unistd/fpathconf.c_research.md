# Research: sources/uclibc-ng/libc/unistd/fpathconf.c

## Purpose

Implements `fpathconf`, returning file-descriptor-specific POSIX limits.

## Important APIs/Data Structures

Handles `_PC_*` names using constants, `fstat`, `fstatfs`, filesystem magic values, and errno handling for indeterminate or invalid values.

## Control Flow

The function switches on `name`, returns compile-time constants when available, queries descriptor/file-system state for link/path limits and pipe buffer behavior, and sets `EINVAL` for unknown names.

## Dependencies

Depends on `<errno.h>`, `<unistd.h>`, `<limits.h>`, `<stddef.h>`, `<fcntl.h>`, `<sys/stat.h>`, and `<sys/statfs.h>`.

## Integration Points

Integrated with applications querying runtime limits for open files and with `pathconf.c` as a sibling path-based implementation.

## Risks

POSIX distinguishes errors from indeterminate `-1` results; errno handling must remain careful. Filesystem-specific limits can drift with kernel behavior.

## Test/Build Signals

Signals are tests for known `_PC_*` values on regular files, pipes, directories, and invalid descriptors/names.
