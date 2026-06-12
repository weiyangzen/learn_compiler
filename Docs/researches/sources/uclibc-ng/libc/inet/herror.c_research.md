# Research: sources/uclibc-ng/libc/inet/herror.c

## Purpose
Implements legacy host resolver error reporting helpers `herror` and `hstrerror`.

## Important APIs/Data Structures
Exports `herror and hstrerror. Uses h_errno`, `a static h_errlist table`, `h_nerr`, `and fallback text Resolver error`.

## Control Flow
`herror` chooses a message based on global `h_errno`, formats an optional caller prefix plus separator, and writes to `stderr`. `hstrerror` returns the table entry for a supplied code or the fallback string.

## Dependencies
Depends on `<netdb.h>` for `h_errno` and resolver error constants, plus stdio for output.

## Integration Points
Used by applications relying on historical resolver APIs. Built with inet support and exports a libc-hidden definition for `herror`.

## Risks
The message table must align with resolver error numeric values. `herror` writes to `stderr`, so tests need to capture output. `h_errno` is global/thread-local depending on libc configuration outside this file.

## Test/Build Signals
Tests should cover each known error code, unknown positive/negative codes, empty/null prefixes for `herror`, and direct `hstrerror` calls.
