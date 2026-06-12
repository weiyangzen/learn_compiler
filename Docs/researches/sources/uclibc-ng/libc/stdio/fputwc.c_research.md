# Research: sources/uclibc-ng/libc/stdio/fputwc.c

## Purpose

`sources/uclibc-ng/libc/stdio/fputwc.c` implements wide-character stdio transfer, with unlocked implementations and locked wrappers for thread-enabled builds.

## Important APIs/Data Structures

Visible functions are `fputwc_unlocked`, `fputwc; compile-time selectors are none; aliases/visibility entries are fputwc_unlocked`, `fputwc_unlocked,putwc_unlocked`, `fputwc_unlocked,fputwc`, `fputwc`, `fputwc_unlocked,putwc`, `fputwc`, `fputwc,putwc. Important data structures referenced by this file include the public ABI types implied by the function family and any internal state exposed through included implementation headers. The central structure is FILE`, including mode flags, buffer cursors, lock state, and narrow/wide orientation markers.

## Control Flow

The unlocked path delegates to wide stdio helpers such as `_wstdio_fwrite` or get/put wide macros and returns `WEOF` on failure. The public locked variant surrounds the unlocked operation with the stream lock when thread support is enabled.

## Dependencies

Depends on `_stdio.h`, uClibc buffer macros, stream validation, internal read/write helpers, errno setting, hidden symbol declarations, and optional `__UCLIBC_HAS_THREADS__` or wchar support.

## Integration Points

Integrates with the public stdio ABI, macro fast paths from headers, libc hidden symbols used by other stdio routines, and higher-level APIs such as `puts`, `printf`, `scanf`, and wide I/O wrappers.

## Risks

Wide stream orientation, `mbstate_t conversion state`, `WEOF` handling, and wchar feature gating are the main risks, especially when mixed with byte-oriented I/O on the same stream.

## Test/Build Signals

Build the selected stdio objects under threaded and non-threaded uClibc configurations where applicable. Exercise libc stdio tests for EOF/error returns, buffering, stream orientation, alias availability, and large-file or wchar feature gates.
