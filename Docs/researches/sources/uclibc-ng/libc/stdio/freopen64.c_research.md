# Research: sources/uclibc-ng/libc/stdio/freopen64.c

## Purpose

`sources/uclibc-ng/libc/stdio/freopen64.c` implements the large-file `freopen` path for reusing an existing `FILE` object with a new file descriptor and mode.

## Important APIs/Data Structures

Visible functions are `none; compile-time selectors are __DO_LARGEFILE`, `freopen`, `FILEDES_ARG; aliases/visibility entries are none. Important data structures referenced by this file include the public ABI types implied by the function family and any internal state exposed through included implementation headers. Key stream data includes __modeflags`, `dynamic allocation flags`, `open-list use counters`, `and the FILEDES_ARG` selector used by the large-file variant.

## Control Flow

The function locks the stream, validates it, increments open-list use, preserves dynamic allocation flags, closes the current descriptor without freeing the `FILE`, calls `_stdio_fopen` to reopen into the same object, marks failed reopen state on error, restores allocation flags, and releases the lock.

## Dependencies

Depends on `_stdio.h`, `_stdio_fopen`, `fclose`, `open-list reference accounting macros`, `stream locks`, `mode flag constants`, `and __DO_LARGEFILE` for the 64-bit entry point.

## Integration Points

Integrates with stdin/stdout/stderr reuse, public `freopen`/`freopen64` ABI, close/reopen logic shared with `fopen`, and open-file-list cleanup in `fflush`/`fclose` code paths.

## Risks

Failure semantics are intentionally delicate: the stream is not freed on reopen failure, allocation flags must be restored, and open-list deletion counters must remain balanced. Filename-NULL mode changes are explicitly not supported here.

## Test/Build Signals

Build the selected stdio objects under threaded and non-threaded uClibc configurations where applicable. Exercise libc stdio tests for EOF/error returns, buffering, stream orientation, alias availability, and large-file or wchar feature gates.
