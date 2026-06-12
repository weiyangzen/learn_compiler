# Research: sources/uclibc-ng/libc/stdio/ungetwc.c

## Purpose

`sources/uclibc-ng/libc/stdio/ungetwc.c` implements pushback of one byte or wide character onto a stdio input stream.

## Important APIs/Data Structures

Visible functions are `ungetwc`; compile-time selectors are `none`; aliases/visibility entries are `ungetwc`. Important data structures referenced by this file include the public ABI types implied by the function family and any internal state exposed through included implementation headers.

## Control Flow

The function validates stream state, transitions to read orientation, checks pushback capacity, records the ungot value and width, clears EOF as required, and returns the pushed value or EOF/WEOF.

## Dependencies

Depends on `_stdio.h` plus the internal stdio helpers, stream locks, errno, allocation, syscall wrappers, or tempname support visible in the file.

## Integration Points

Integrates with the public stdio ABI and with lower-level uClibc stream, descriptor, allocation, and filesystem helpers used by neighboring stdio functions.

## Risks

Pushback state can conflict with buffer pointers, file position accounting, wide conversion state, and repeated ungetc/ungetwc calls.

## Test/Build Signals

Build the selected stdio objects under threaded and non-threaded uClibc configurations where applicable. Exercise libc stdio tests for EOF/error returns, buffering, stream orientation, alias availability, and large-file or wchar feature gates.
