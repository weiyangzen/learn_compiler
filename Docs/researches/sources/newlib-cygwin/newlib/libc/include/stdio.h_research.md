# Research: sources/newlib-cygwin/newlib/libc/include/stdio.h

## Purpose
This public header declares Newlib's standard I/O API, stream types, buffering constants, reentrant variants, unlocked functions, memory streams, large-file variants, and internal fast I/O macros.

## Important APIs/data structures
It defines `FILE`, `fpos_t`, optional `fpos64_t`, `off_t`, `ssize_t`, buffering and stream flag macros, `stdin`, `stdout`, `stderr`, standard functions like `fopen`, `fclose`, `printf`, `scanf`, `fread`, `fwrite`, `fseek`, `ftell`, POSIX/GNU extensions, reentrant `_foo_r` variants, and cookie I/O types and `fopencookie`.

## Control flow
Feature macros gate POSIX, XSI, BSD, GNU, large-file, and Newlib extension declarations. Macros implement fast `getc`/`putc`, stream-state checks, and unlocked aliases depending on configuration.

## Dependencies
It includes `"_ansi.h"`, `<sys/cdefs.h>`, `<stddef.h>`, `<stdarg.h>`, `<sys/reent.h>`, `<sys/_types.h>`, `<sys/stdio.h>`, and optionally `<ssp/stdio.h>`.

## Integration points
The stream layout comes from Newlib reentrancy and system stdio headers. Many libc components and applications rely on the reentrant variants for thread-aware errno/state handling.

## Risks
`FILE` internals are exposed enough for macros and `stdio_ext.h`, so layout changes are high risk. Deprecated APIs such as `gets` remain visible under some profiles. Fortify and unlocked macros can alter function-name behavior.

## Test/build signals
Tests should compile under multiple feature profiles, exercise buffered/unbuffered I/O, formatted I/O, memory streams, cookie streams, large-file APIs, unlocked operations, and fortify-enabled stdio.
