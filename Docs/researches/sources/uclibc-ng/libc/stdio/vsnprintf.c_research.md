# Research: sources/uclibc-ng/libc/stdio/vsnprintf.c

## Purpose

`sources/uclibc-ng/libc/stdio/vsnprintf.c` implements a public printf-family wrapper that prepares a target stream or string buffer and delegates to a `v*printf` worker.

## Important APIs/Data Structures

Visible functions are `vsnprintf`, `snpf_write; compile-time selectors are COOKIE; aliases/visibility entries are vsnprintf`, `vsnprintf`, `vsnprintf. Important data structures referenced by this file include the public ABI types implied by the function family and any internal state exposed through included implementation headers. Key structures are FILE`, `va_list`, format strings, output cookies for memory/string variants, and extension tables where enabled.

## Control Flow

The wrapper initializes a `va_list`, routes output to `stdout`, a `FILE *`, a fixed buffer, a dynamically allocated buffer, a file descriptor, or a wide-character destination, calls the corresponding `v*printf` routine, then finalizes the `va_list` and returns the formatted length or error.

## Dependencies

Depends on `_stdio.h`, `stdarg.h`, `wchar.h for wide variants`, `string-stream helpers for buffer variants`, `and the shared vfprintf/vsnprintf`/wide formatting engines.

## Integration Points

Integrates with the public formatted-output ABI, hidden libc calls from other subsystems, memory stream helpers, file descriptor output, and optional GNU printf-extension registration.

## Risks

Risks include format parser ABI compatibility, va_list lifetime mistakes, buffer termination and truncation semantics, integer overflow in output counts, extension hook safety, and wide/narrow orientation conflicts.

## Test/Build Signals

Build the selected stdio objects under threaded and non-threaded uClibc configurations where applicable. Exercise libc stdio tests for EOF/error returns, buffering, stream orientation, alias availability, and large-file or wchar feature gates.
