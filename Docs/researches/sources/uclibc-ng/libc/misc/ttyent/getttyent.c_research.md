# Research: sources/uclibc-ng/libc/misc/ttyent/getttyent.c

## Purpose

`getttyent.c` implements BSD-style terminal database access for `/etc/ttys`, including iteration, lookup by terminal name, and stream lifecycle management.

## Important APIs and Data Structures

Important APIs are `setttyent`, `getttyent`, `endttyent`, `and getttynam. Important data structures are the static FILE *tf`, `static struct ttyent tty`, `the dynamically allocated line buffer`, `and parser helpers skip and value. Status bits include TTY_ON and TTY_SECURE`, `and fields include ty_name`, `ty_getty`, `ty_type`, `ty_window`, `and ty_comment`.

## Control Flow

`setttyent` opens or rewinds `_PATH_TTYS` and switches stdio locking to caller-managed mode when threads are enabled. `getttyent` reads lines, skips oversized/comment/blank records, tokenizes quoted fields in place, parses flags and `window=` values, assigns comments, and returns the static `tty`. `getttynam` rewinds, iterates until a matching `ty_name`, then closes the file.

## Dependencies

Dependencies include `<ttyent.h>`, `<stdio.h>`, `<ctype.h>`, `<string.h>`, `<stdlib.h>`, `optional <stdio_ext.h>`, `_PATH_TTYS`, and uClibc stdio locking macros.

## Integration Points

This file integrates `/etc/ttys` parsing with libc callers such as login/session tooling that use `getttyent` or `getttynam`. Hidden definitions expose internal libc linkage while still providing public symbols.

## Risks

Risks include static return storage, a static shared input buffer, hard `BUFSIZ` line truncation behavior, in-place token mutation, and process-global file state. Thread locking protects the file operation but not independent persistent copies of returned strings after the next call.

## Test and Build Signals

Build signals are unconditional inclusion by the ttyent make fragment. Test signals should cover quoted fields, comments, oversized records, `on`, `off`, `secure`, `window=`, `repeated setttyent`, `endttyent`, and concurrent callers if thread support is enabled.
