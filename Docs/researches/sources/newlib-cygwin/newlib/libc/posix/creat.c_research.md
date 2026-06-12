# Research: sources/newlib-cygwin/newlib/libc/posix/creat.c

## Purpose
`creat.c` implements the POSIX `creat` wrapper in terms of `open`.

## Important APIs/data structures
The public API is `int creat(const char *path, mode_t mode)`. It calls `open(path, O_WRONLY | O_CREAT | O_TRUNC, mode)`.

## Control flow
The function has a single path: delegate to `open` with write-only, create, and truncate flags, then return the resulting file descriptor or error.

## Dependencies
The file includes `<fcntl.h>` for `open`, `mode_t`, and open flags. It depends on the target's `open` implementation.

## Integration points
This compatibility wrapper supports code that still calls `creat`, including f2c and SPEC benchmark use noted in the source. It is included in the POSIX source set by `Makefile.inc`.

## Risks
All semantics are inherited from `open`; target-specific behavior around permissions, umask, and filesystem support applies. If `open` is macro-renamed by namespace headers in another context, this simple file would need matching treatment.

## Test/build signals
Tests should verify that `creat` creates a new file, truncates an existing file, opens it write-only, applies mode bits subject to umask, and propagates `open` errors.
