# Research: sources/newlib-cygwin/newlib/libc/stdio/mktemp.c

## Purpose
Implements temporary file and directory name generation for reentrant and public `mktemp`, `mkstemp`, `mkstemps`, `mkostemp`, `mkostemps`, and `mkdtemp` APIs.

## Important APIs/Data Structures
Key APIs are `_gettemp`, `_mktemp_r`, `_mkstemp_r`, `_mkstemps_r`, `_mkostemp_r`, `_mkostemps_r`, `_mkdtemp_r`, and non-reentrant wrappers. Data structures are the caller-supplied mutable template string, optional output file descriptor, `struct stat`/`stat64`, suffix length, and open flags.

## Control Flow
`_gettemp` validates that the template has at least six `X` characters before any suffix, seeds them with the process id, validates the containing directory, then probes candidates. Depending on mode it calls `_mkdir_r`, `_open_r` with `O_CREAT|O_EXCL|O_RDWR`, or `_stat_r`/`_stat64_r`; on `EEXIST` it advances the generated characters through digits and letters until a free candidate is found or the namespace is exhausted.

## Dependencies
Depends on reentrant `getpid`, `open`, `mkdir`, `stat`, errno storage, `ctype.h`, `fcntl.h`, and `O_BINARY`/`O_ACCMODE` platform definitions. Some APIs are gated by `_ELIX_LEVEL` and `HAVE_MKDIR`.

## Integration Points
Feeds libc temporary-file APIs and relies on the OS layer for atomic creation when opening files. Public wrappers pass `_REENT`; reentrant wrappers accept explicit `struct _reent` for errno and syscall routing.

## Risks
`mktemp` remains a documented security risk because it only returns a name and leaves a race before later creation. Template mutation is in-place, suffix length validation must be precise, and flag masking in `mkostemp` must prevent callers from changing access mode while preserving other creation flags.

## Test/Build Signals
Tests should cover bad templates, suffix handling, missing or non-directory parents, collision retry, successful exclusive creation, directory creation, errno propagation, and `O_BINARY` or caller flag behavior on targets that distinguish text/binary mode.
