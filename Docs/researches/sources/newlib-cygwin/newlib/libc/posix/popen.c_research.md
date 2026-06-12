# Research: sources/newlib-cygwin/newlib/libc/posix/popen.c

## Purpose
`popen.c` implements `popen` and `pclose`, tying a stdio stream to a child shell command through a pipe.

## Important APIs/data structures
Public APIs are `FILE *popen(const char *program, const char *type)` and `int pclose(FILE *iop)`. Static `struct pid` records the stream pointer, child pid, and next link in `pidlist`, allowing `pclose` to wait for the matching child and allowing children to close prior popen descriptors.

## Control flow
`popen` validates mode `r`, `w`, and optional `e`, allocates a pid record, creates a pipe, and `vfork`s. The child wires the pipe to stdout or stdin with `dup2`, closes unneeded descriptors and prior popen streams, then executes `/bin/sh -c program`; failure exits 127. The parent wraps the appropriate pipe end in `fdopen`, optionally sets `FD_CLOEXEC`, links the record, and returns the stream. `pclose` closes the stream, finds the record, waits for the child with EINTR retry, unlinks the record, frees it, and returns the wait status.

## Dependencies
The file is excluded under `_NO_POPEN`. It depends on pipe, vfork, dup2, close, execl, `_exit`, fdopen/fclose/fileno, fcntl when available, waitpid, malloc/free, `_PATH_BSHELL`, and standard errno/wait headers.

## Integration points
`Makefile.inc` includes this at ELIX level 4 and documents it through `popen.def`. It relies on exec support and stdio being functional.

## Risks
`pidlist` is global and not protected by locks, so concurrent `popen`/`pclose` calls can race. `vfork` requires the child to avoid unsafe operations before exec, but this code closes descriptors and iterates global state. The source comments assume `fdopen` cannot fail; if it does, resources could leak.

## Test/build signals
Tests should cover read and write modes, invalid modes, close-on-exec mode, shell exec failure status 127, `pclose` on non-popen streams, EINTR wait retry, and descriptor cleanup across multiple popen calls.
