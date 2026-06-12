# Research: sources/uclibc-ng/libc/stdio/gets.c

## Purpose

`sources/uclibc-ng/libc/stdio/gets.c` provides the obsolete `gets` interface for legacy ABI compatibility.

## Important APIs/Data Structures

Visible functions are `none`; compile-time selectors are `none`; aliases/visibility entries are `none`. Important data structures referenced by this file include the public ABI types implied by the function family and any internal state exposed through included implementation headers.

## Control Flow

The function reads from `stdin` until newline or EOF and stores bytes into the caller buffer without a size argument, then terminates the string.

## Dependencies

Depends on `_stdio.h` plus the internal stdio helpers, stream locks, errno, allocation, syscall wrappers, or tempname support visible in the file.

## Integration Points

Integrates with the public stdio ABI and with lower-level uClibc stream, descriptor, allocation, and filesystem helpers used by neighboring stdio functions.

## Risks

The interface is inherently unsafe because no destination size is known; compatibility must not hide buffer-overflow risk.

## Test/Build Signals

Build the selected stdio objects under threaded and non-threaded uClibc configurations where applicable. Exercise libc stdio tests for EOF/error returns, buffering, stream orientation, alias availability, and large-file or wchar feature gates.
