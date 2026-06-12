# Research: sources/uclibc-ng/libc/stdio/getdelim.c

## Purpose

`sources/uclibc-ng/libc/stdio/getdelim.c` implements dynamic line/delimiter input for a `FILE *`, growing caller-owned storage as needed.

## Important APIs/Data Structures

Visible functions are `getdelim`; compile-time selectors are `GETDELIM_GROWBY`; aliases/visibility entries are `getdelim`. Important data structures referenced by this file include the public ABI types implied by the function family and any internal state exposed through included implementation headers.

## Control Flow

The function validates pointers, allocates or grows the buffer, reads until delimiter, EOF, or error, preserves the terminating byte, NUL-terminates the result, and returns the byte count or -1.

## Dependencies

Depends on `features.h`, `_stdio.h` plus the internal stdio helpers, stream locks, errno, allocation, syscall wrappers, or tempname support visible in the file.

## Integration Points

Integrates with the public stdio ABI and with lower-level uClibc stream, descriptor, allocation, and filesystem helpers used by neighboring stdio functions.

## Risks

Allocation growth, partial lines at EOF, delimiter retention, integer overflow, and caller buffer ownership are the main hazards.

## Test/Build Signals

Build the selected stdio objects under threaded and non-threaded uClibc configurations where applicable. Exercise libc stdio tests for EOF/error returns, buffering, stream orientation, alias availability, and large-file or wchar feature gates.
