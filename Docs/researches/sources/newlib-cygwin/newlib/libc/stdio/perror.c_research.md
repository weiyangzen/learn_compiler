# Research: sources/newlib-cygwin/newlib/libc/stdio/perror.c

## Purpose
Prints the current or reentrant errno message to standard error with an optional user prefix.

## Important APIs/Data Structures
`_perror_r` and `perror`; uses `_strerror_r`, `_write_r`, `_stderr_r`, `fileno`, and stream locks.

## Control Flow
The reentrant function resolves errno text, locks stderr, writes the prefix, separator, message, and newline directly to the stderr file descriptor, then unlocks. The public wrapper passes `_REENT`.

## Dependencies
Depends on reentrant errno storage, strerror, low-level write, and stderr stream access.

## Integration Points
Integrates error reporting with stdio while bypassing buffered writes after flushing stderr, preserving predictable diagnostic output.

## Risks
Partial writes and direct file-descriptor output can diverge from buffered stdio state if locking or flushing is wrong. Null prefix and errno changes during helper calls must be handled carefully.

## Test/Build Signals
Tests should cover null and non-null prefixes, errno text, newline emission, stderr locking, and write failure tolerance.
