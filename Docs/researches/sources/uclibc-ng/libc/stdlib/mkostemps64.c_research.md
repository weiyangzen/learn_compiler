# Research: sources/uclibc-ng/libc/stdlib/mkostemps64.c

## Purpose

`sources/uclibc-ng/libc/stdlib/mkostemps64.c` implements the temporary-name API `mkostemps64` for creating or naming a unique large-file file descriptor with suffix from an `XXXXXX` template.

## Important APIs and Data Structures

Important APIs are `mkostemps64` and the shared tempname helper `__gen_tempname` from `../misc/internals/tempname.h`. Local parameters include the mutable template string and suffixlen and flags; selected functions pass mode constants for directory creation, file creation, or name generation.

## Control Flow

`mkostemps64` validates or forwards the template, invokes `__gen_tempname` with the right mode, suffix length, and open flags, then returns either the modified template, a file descriptor, or `NULL`/`-1` on failure.

## Dependencies

Direct dependencies: `<stdio.h>`, `<stdlib.h>`, `<fcntl.h>`, `"../misc/internals/tempname.h"` The helper owns randomness, collision handling, and filesystem creation semantics; this file supplies the API-specific wrapper arguments.

## Integration Points

It integrates with stdlib temporary-file entry points and libc filesystem/open helpers. The 64-bit variants provide large-file-compatible symbols while sharing the same tempname mechanism.

## Risks

Risks include predictable names if helper semantics change, incorrect suffix length forwarding, missing close-on-exec or open flags in `mkostemp*`, and security regressions if `mktemp` is used for creation rather than only naming.

## Test and Build Signals

Signals are object compilation and filesystem tests that create templates with six `X` characters, verify uniqueness, verify suffix preservation where applicable, and check failure behavior for malformed templates. Detected local functions: mkostemps64.
