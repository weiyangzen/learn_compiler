# Research: sources/newlib-cygwin/newlib/libc/posix/execvp.c

## Purpose
`execvp.c` implements `execvp`, executing a file by searching the colon-separated `PATH` environment variable when the file name has no slash.

## Important APIs/data structures
The public API is `int execvp(const char *file, char * const argv[])`. Static helper `strccpy` copies a path component up to `:`. The implementation uses `MAXNAMLEN` as the fixed buffer size and `PATH_DELIM` as `':'`.

## Control flow
If `PATH` is unset, the function calls `execv(file, argv)`. If `file` contains `/`, it also calls `execv` directly. Otherwise it loops over each PATH component, treats empty components as the current directory, appends a slash when needed, appends the file name, and calls `execv`. It continues after `ENOENT` but returns immediately for other errors. If no candidate succeeds, it returns `-1`.

## Dependencies
The file is compiled only when `_NO_EXECVE` is not defined. It depends on `<stdlib.h>`, `<unistd.h>`, `<dirent.h>` for `MAXNAMLEN`, `<string.h>`, `<errno.h>`, and `execv` from the same directory.

## Integration points
`execlp.c` delegates to this function. This file bridges environment handling, path search, and the lower-level `execv`/`_execve` implementation.

## Risks
The fixed `char buf[MAXNAMLEN]` can overflow with long PATH components or file names because `strcat` is used without bounds checks. It only skips `ENOENT`; POSIX `execvp` often has nuanced handling for `EACCES`, scripts, and default PATH behavior that may not be fully represented here.

## Test/build signals
Tests should cover unset PATH, slash-containing file names, empty PATH components, trailing slashes in PATH components, ENOENT continuation, and non-ENOENT early failure. Long path tests are important for identifying buffer risks.
