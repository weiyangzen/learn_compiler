# Research: sources/newlib-cygwin/newlib/libc/stdio/putwc_u.c

## Purpose
Implements unlocked wide-character output to a specified stream.

## Important APIs/Data Structures
`_putwc_unlocked_r` and `putwc_unlocked`; delegates to `_fputwc_unlocked_r`/`fputwc_unlocked`.

## Control Flow
Writes the wide character through the unlocked wide-output path, relying on caller synchronization.

## Dependencies
Depends on unlocked wide stdio support.

## Integration Points
Complements locked `putwc` for explicit-lock or single-threaded code.

## Risks
Concurrent use without external locking can corrupt stream conversion/buffer state.

## Test/Build Signals
Runtime signals include parity with `putwc` when locking is otherwise controlled.

Additional research note: The wrapper keeps the unlocked contract explicit: it does not initialize buffering, alter orientation directly, or translate errors itself; all of that remains in `_fputwc_unlocked_r`. This makes the file a useful build signal for whether unlocked wide stdio symbols are exported consistently with the locked wide APIs.
