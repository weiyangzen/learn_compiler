# Research: sources/newlib-cygwin/newlib/libc/stdio/putc.c

## Purpose
Implements locked single-byte output to a specified stream.

## Important APIs/Data Structures
`_putc_r` and `putc`; uses `__sputc_r` plus `_newlib_flockfile_*`.

## Control Flow
The function locks the stream, writes one byte through the stdio put macro/path, unlocks, and returns the byte or `EOF`.

## Dependencies
Depends on `local.h`, `FILE` buffer state, and stream locking.

## Integration Points
Used by character-output APIs and as the basic locked byte output primitive for libc callers.

## Risks
Must preserve lock/unlock pairing on all paths and rely on lower layers to set stream error flags on failure.

## Test/Build Signals
Runtime signals include output to buffered and unbuffered streams, EOF/error behavior, and concurrent locked access.

Additional research note: The locked wrapper is the safe public path for concurrent code and should be the reference behavior for the unlocked variant. Its correctness depends on the private lock macros from `local.h`, including cancellation-safe lock handling on POSIX-thread builds.
