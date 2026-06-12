# Research: sources/uclibc-ng/libc/stdio/tmpfile.c

## Purpose

`sources/uclibc-ng/libc/stdio/tmpfile.c` implements temporary-name or temporary-file creation for stdio callers.

## Important APIs/Data Structures

Visible functions are `tmpfile`; compile-time selectors are `none`; aliases/visibility entries are `tmpfile,tmpfile64`. Important data structures referenced by this file include the public ABI types implied by the function family and any internal state exposed through included implementation headers.

## Control Flow

The function delegates name generation to the internal tempname helper, combines configured directories and prefixes, and for `tmpfile` opens an unlinked file as a `FILE *`.

## Dependencies

Depends on `features.h`, `stdio.h`, `sys/stat.h`, `unistd.h`, `../misc/internals/tempname.h`, `not-cancel.h` plus the internal stdio helpers, stream locks, errno, allocation, syscall wrappers, or tempname support visible in the file.

## Integration Points

Integrates with the public stdio ABI and with lower-level uClibc stream, descriptor, allocation, and filesystem helpers used by neighboring stdio functions.

## Risks

Name races for name-returning APIs, directory selection, permissions, unlink-on-close behavior, and large-file aliases must be handled carefully.

## Test/Build Signals

Build the selected stdio objects under threaded and non-threaded uClibc configurations where applicable. Exercise libc stdio tests for EOF/error returns, buffering, stream orientation, alias availability, and large-file or wchar feature gates.
