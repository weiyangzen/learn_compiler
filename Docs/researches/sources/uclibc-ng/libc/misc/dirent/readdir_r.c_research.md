# Research: sources/uclibc-ng/libc/misc/dirent/readdir_r.c

## Purpose

`readdir_r.c` implements the reentrant-style `readdir_r` wrapper using the same buffered stream traversal as `readdir` but copying each record into caller-provided storage.

## Important APIs/Data Structures

- Public API: `int readdir_r(DIR *dir, struct dirent *entry, struct dirent **result)`.
- Macro parameters: `__READDIR_R`, `__DIRENT_TYPE`, `and __GETDENTS` for 64-bit inclusion.
- Copies with `memcpy(entry, de, de->d_reclen)`.

## Control Flow

The function validates the stream, locks it, refills the buffer when needed, locates the next record, advances offsets, copies the record to `entry`, sets `*result`, unlocks, and returns either zero or an errno-style value.

## Dependencies

It depends on `<dirent.h>`, `<errno.h>`, `<string.h>`, `<stddef.h>`, `and dirstream.h`.

## Integration Points

It supports legacy callers that require `readdir_r`, and `readdir64_r.c` reuses it with 64-bit macros.

## Risks

The API requires the caller's `entry` buffer to be large enough for `d_reclen`; this historical interface is easy to misuse. Like `readdir`, end and error behavior depends on `getdents` results and errno.

## Test/Build Signals

Tests should cover null directory input, end-of-directory with `*result == NULL`, and successful copy of entries with long names. Build signal is `libc_hidden_def(__READDIR_R)` and possible 64-bit alias.
