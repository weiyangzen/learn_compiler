# Research: sources/newlib-cygwin/newlib/libc/signal/psignal.c

## Purpose
Implements `psignal`, printing a signal description to standard error.

## Important APIs/Data Structures
`psignal`, `WRITE_STR`, `strsignal`, `stderr`, and `write`.

## Control Flow
If a prefix is non-null and nonempty, the function writes it followed by colon-space, then writes `strsignal(sig)`, and finally emits a newline adjusted for text-mode CRLF when `stderr` has `__SCLE`.

## Dependencies
`_ansi.h`, `stdio.h`, `string.h`, `unistd.h`, and the signal string provider.

## Integration Points
Provides POSIX signal diagnostic output and participates in the signal documentation chapter.

## Risks
It writes directly to file descriptor 2, bypassing stdio buffering. The text-mode check relies on newlib FILE internals.

## Test/Build Signals
Compiled when `HAVE_SIGNAL_DIR` includes signal sources. Tests should verify prefix/no-prefix output, invalid signal text through `strsignal`, and CRLF behavior on text-mode targets.
