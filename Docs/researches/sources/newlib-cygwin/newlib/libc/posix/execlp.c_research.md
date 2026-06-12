# Research: sources/newlib-cygwin/newlib/libc/posix/execlp.c

## Purpose
`execlp.c` implements `execlp`, the variadic exec wrapper that searches `PATH` through `execvp`.

## Important APIs/data structures
The public API is `int execlp(const char *path, const char *arg0, ...)`. It constructs a NULL-terminated `argv` array from varargs using `alloca` by default or `malloc` under `_EXECL_USE_MALLOC`.

## Control flow
The function counts varargs through NULL, allocates `argv`, populates it, calls `execvp(path, argv)`, then frees the array on return when malloc was used. A successful exec does not return.

## Dependencies
The file is compiled only when `_NO_EXECVE` is not defined. It includes `<unistd.h>`, `<stdarg.h>`, and allocation headers according to configuration. It depends on `execvp` from the same POSIX directory.

## Integration points
This wrapper reuses `execvp.c` for `PATH` search semantics and is part of the ELIX level 3 exec-family source set.

## Risks
Invalid or unterminated varargs lead to undefined behavior. The fixed allocation strategy has the same stack-overflow versus async-signal-safety tradeoff as `execl.c`. `execvp` uses a fixed `MAXNAMLEN` buffer, so long PATH entries can be risky there.

## Test/build signals
Tests should verify PATH lookup, direct execution when the file contains a slash via `execvp`, argument vector construction, and failure propagation. Build signals include successful linkage with `execvp` and `_execve` support.
