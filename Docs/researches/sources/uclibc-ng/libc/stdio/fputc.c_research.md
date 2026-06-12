# Research: sources/uclibc-ng/libc/stdio/fputc.c

## Purpose

`sources/uclibc-ng/libc/stdio/fputc.c` implements byte-oriented stdio input or output, with fast buffered paths, unlocked bodies, and locked wrappers as configured.

## Important APIs/Data Structures

Visible functions are `__fputc_unlocked`, `fputc; compile-time selectors are none; aliases/visibility entries are __fputc_unlocked`, `__fputc_unlocked,fputc_unlocked`, `__fputc_unlocked,putc_unlocked`, `__fputc_unlocked,fputc`, `fputc`, `__fputc_unlocked,putc`, `fputc`, `fputc,putc. Important data structures referenced by this file include the public ABI types implied by the function family and any internal state exposed through included implementation headers. The central structure is FILE`, including mode flags, buffer cursors, lock state, and narrow/wide orientation markers.

## Control Flow

The unlocked path validates the stream, uses get/put buffer macros when possible, transitions stream mode when required, and returns the byte value or `EOF`. The locked path wraps the same operation with uClibc stdio locking unless user locking disables it.

## Dependencies

Depends on `_stdio.h`, uClibc buffer macros, stream validation, internal read/write helpers, errno setting, hidden symbol declarations, and optional `__UCLIBC_HAS_THREADS__` or wchar support.

## Integration Points

Integrates with the public stdio ABI, macro fast paths from headers, libc hidden symbols used by other stdio routines, and higher-level APIs such as `puts`, `printf`, `scanf`, and wide I/O wrappers.

## Risks

Line-buffer commits, buffer pointer rollback on write failure, user-locking semantics, and stream orientation transitions can change visible behavior for callers.

## Test/Build Signals

Build the selected stdio objects under threaded and non-threaded uClibc configurations where applicable. Exercise libc stdio tests for EOF/error returns, buffering, stream orientation, alias availability, and large-file or wchar feature gates.
