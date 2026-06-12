# Research: sources/uclibc-ng/include/stdio.h

## Purpose

`stdio.h` declares the C/POSIX standard I/O API, stream types, buffering constants, standard streams, formatted I/O, character/string/binary I/O, positioning, errors, pipes, terminal names, and locking helpers.

## Important APIs and Data Structures

Important types and macros include `FILE`, `__FILE`, `fpos_t`, `fpos64_t`, `_IOFBF`, `_IOLBF`, `_IONBF`, `BUFSIZ`, `EOF`, `seek constants`, `P_tmpdir`, `L_tmpnam`, `FOPEN_MAX`, `and the standard streams. APIs cover file lifecycle`, `temp files`, `fopen/fdopen/memory streams`, `buffering`, `printf/scanf families`, `character and string I/O`, `getdelim/getline`, `binary I/O`, `seek/tell/position APIs including 64-bit variants`, `error queries`, `perror`, `fileno`, `popen`, `ctermid`, and stream locks.

## Control Flow

Control flow is almost entirely preprocessor feature selection: `__need_FILE` modes expose only stream typedefs; full inclusion imports uClibc stdio internals, large-file redirects, unlocked macro overrides, and optional GNU/POSIX/XOPEN APIs.

## Dependencies

Dependencies include `<features.h>`, `<stddef.h>`, `<bits/types.h>`, `<stdarg.h>`, `<bits/uClibc_stdio.h>`, `and <bits/stdio_lim.h>`.

## Integration Points

It integrates with libc stdio implementation files, virtually all C applications, large-file ABI redirection, custom streams, and POSIX process/terminal utilities.

## Risks

Risks include macro/function duality for fast stdio operations, large-file redirection mismatches, disabled uClibc features, deprecated unsafe APIs such as `gets`/temp-name functions, and ABI sensitivity of `FILE` internals.

## Test and Build Signals

Signals include broad libc header compile tests, stdio unit tests for formatting/scanning/buffering/locking, large-file builds with and without `__USE_FILE_OFFSET64`, and warnings for deprecated APIs.
