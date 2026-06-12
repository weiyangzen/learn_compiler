# Research: sources/newlib-cygwin/newlib/libc/stdio/remove.c

## Purpose
Implements file removal for public and reentrant stdio APIs.

## Important APIs/Data Structures
`_remove_r` and `remove`; delegates to `_unlink_r`.

## Control Flow
The function passes the filename to the reentrant unlink syscall and returns its status. The public wrapper uses `_REENT`.

## Dependencies
Depends on reentrant unlink support and errno propagation from the OS layer.

## Integration Points
Connects ISO C `remove` to the platform file deletion primitive.

## Risks
Targets where directories require `rmdir` may not match broader POSIX `remove` expectations if unlink cannot remove directories.

## Test/Build Signals
Tests should cover successful deletion, missing files, permission failures, and errno propagation.

Additional research note: The wrapper is a thin ISO C surface over `_unlink_r`, so it does not inspect stream state or close open `FILE` objects before removal. Tests should avoid assuming POSIX directory-removal semantics unless the target unlink layer documents them.
