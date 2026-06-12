# Research: sources/uclibc-ng/libc/misc/error/error.c

## Purpose

`error.c` implements GNU `error` and `error_at_line`, diagnostic helpers for command-line utilities.

## Important APIs/Data Structures

- Public globals: `error_message_count`, `error_one_per_line`, `and error_print_progname`.
- Public APIs: `error(status, errnum, message, ...)` and `error_at_line(status, errnum, file_name, line_number, message, ...)`.
- Fatal behavior: exits when `status` is nonzero.

## Control Flow

Both functions flush stdout, print either a custom program-name hook or `__uclibc_progname`, format the caller message, append `strerror(errnum)` when requested, increment `error_message_count`, print a newline, and optionally exit. `error_at_line` can suppress repeated diagnostics for the same file and line when `error_one_per_line` is set.

## Dependencies

It depends on `<stdio.h>`, `<stdarg.h>`, `<stdlib.h>`, `<string.h>`, `<error.h>`, `and __uclibc_progname`.

## Integration Points

It integrates GNU-compatible utility diagnostics into libc and shares process-wide state through its public globals.

## Risks

The globals are process-wide and unsynchronized, so concurrent use can race. `error_one_per_line` tracks the last file pointer/string and line statically. Fatal status exits immediately.

## Test/Build Signals

Build signal is feature gate `UCLIBC_HAS_GNU_ERROR`. Runtime tests should check message count increments, errno suffixes, one-per-line suppression, custom program-name hook, and fatal exit status.
