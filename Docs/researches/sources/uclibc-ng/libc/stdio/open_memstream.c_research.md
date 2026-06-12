# Research: sources/uclibc-ng/libc/stdio/open_memstream.c

## Purpose

`sources/uclibc-ng/libc/stdio/open_memstream.c` implements a writable memory stream backed by a dynamically resized buffer and caller-visible pointer/size outputs.

## Important APIs/Data Structures

Visible functions are `oms_write`, `oms_seek`, `oms_close; compile-time selectors are COOKIE`, `MEMSTREAM_BUFSIZ; aliases/visibility entries are open_memstream`. Important data structures referenced by this file include the public ABI types implied by the function family and any internal state exposed through included implementation headers.

## Control Flow

Cookie write, seek, and close callbacks grow the buffer, maintain the current position and logical size, NUL-terminate data, and update the caller-provided `char **` and `size_t *` on flush/close.

## Dependencies

Depends on `features.h`, `_stdio.h` plus the internal stdio helpers, stream locks, errno, allocation, syscall wrappers, or tempname support visible in the file.

## Integration Points

Integrates with the public stdio ABI and with lower-level uClibc stream, descriptor, allocation, and filesystem helpers used by neighboring stdio functions.

## Risks

Buffer ownership, realloc failure, seek holes, NUL termination, and callback lifetime mistakes can corrupt caller-visible memory stream state.

## Test/Build Signals

Build the selected stdio objects under threaded and non-threaded uClibc configurations where applicable. Exercise libc stdio tests for EOF/error returns, buffering, stream orientation, alias availability, and large-file or wchar feature gates.
