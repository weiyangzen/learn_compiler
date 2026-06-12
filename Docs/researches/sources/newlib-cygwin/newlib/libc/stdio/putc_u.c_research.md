# Research: sources/newlib-cygwin/newlib/libc/stdio/putc_u.c

## Purpose
Implements unlocked single-byte output to a specified stream.

## Important APIs/Data Structures
`_putc_unlocked_r` and `putc_unlocked`; uses `__sputc_r` without local locking.

## Control Flow
The wrapper writes directly through the put macro and returns the result, assuming the caller has handled locking if needed.

## Dependencies
Depends on stdio buffer macros and compile-time unlocked support.

## Integration Points
Complements `putc.c` for performance-sensitive code inside explicit `flockfile` regions.

## Risks
Unsafe concurrent use can corrupt stream buffers; behavior must match the locked function except for synchronization.

## Test/Build Signals
Runtime signals include matching byte output with `putc`, plus use under caller-held locks.

Additional research note: The unlocked form is often used by macros and tight loops, so its value is preserving the shortest path through `__sputc_r` while still sharing all buffer-full behavior with locked output. It should be compared against `putc` under identical stream states to confirm only locking differs.
