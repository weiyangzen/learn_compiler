# Research: sources/nasm/nasmlib/realpath.c

## Purpose
Provides a portable `nasm_realpath` wrapper that returns an allocated canonical path when possible and falls back to duplicating the input.

## Important APIs/Data Structures
Exports `nasm_realpath(const char *rel_path)`. Implementation varies among `canonicalize_file_name`, POSIX `realpath`, Windows `_fullpath`, and a fallback duplicate.

## Control Flow
The selected implementation attempts canonicalization. POSIX fallback handles systems where `realpath(path, NULL)` is unsupported by allocating a path-size buffer, retrying, trimming, and returning duplicate input on failure.

## Dependencies
Depends on configure macros, `compiler.h`, `nasmlib.h`, `errno`, optional `unistd.h`, and path limit headers.

## Integration Points
Used by debug output such as CodeView to record full source/output paths and by any code needing best-effort canonicalization.

## Risks
Fallback can allocate a large guessed buffer. Failure returns the original relative string duplicated, so callers cannot assume the result is canonical.

## Test/Build Signals
Tests should cover existing paths, missing paths, relative paths, and platform fallback branches where feasible.
