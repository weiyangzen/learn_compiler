# Research: sources/newlib-cygwin/newlib/libc/posix/execv.c

## Purpose
`execv.c` implements `execv`, executing a path with a caller-supplied argument vector and the process environment.

## Important APIs/data structures
The public API is `int execv(const char *path, char * const argv[])`. It uses a static `char ***p_environ = &environ` indirection and calls `_execve(path, argv, *p_environ)`.

## Control flow
The function directly delegates to `_execve` and returns only if execution fails.

## Dependencies
The file is compiled only when `_NO_EXECVE` is not defined. It includes `<unistd.h>` and depends on target `_execve` plus global `environ`.

## Integration points
`execv` is the environment-inheriting base wrapper used by `execvp.c`. It is part of the POSIX exec-family source set controlled by `Makefile.inc`.

## Risks
The argv array must be NULL-terminated and valid until `_execve` consumes it. The environment pointer indirection is intended to avoid user-defined `environ` issues, but correctness still depends on Newlib's `environ` symbol behavior.

## Test/build signals
Tests should verify `_execve` receives the original argv and current environment and that errors propagate. Build signals include exclusion under `_NO_EXECVE` and successful linkage with target syscall support.
