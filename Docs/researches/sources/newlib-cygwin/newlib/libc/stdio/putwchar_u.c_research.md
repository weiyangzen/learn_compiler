# Research: sources/newlib-cygwin/newlib/libc/stdio/putwchar_u.c

## Purpose
Implements unlocked wide-character output to stdout.

## Important APIs/Data Structures
`_putwchar_unlocked_r` and `putwchar_unlocked`; delegates to `_fputwc_unlocked_r`.

## Control Flow
Locates stdout and writes the wide character without local locking.

## Dependencies
Depends on stdout access and unlocked wide output.

## Integration Points
Used in explicit-lock or single-threaded wide-output paths.

## Risks
Unsafe concurrency can corrupt stdout or conversion state.

## Test/Build Signals
Runtime signals include parity with locked `putwchar` in controlled locking contexts.

Additional research note: The file is intentionally narrow, but it still participates in the same reentrant stdout selection model as other stdio wrappers: the `_r` form takes explicit state and the public form uses the current global reent structure. Important compatibility checks are that `WEOF` is returned unchanged from the lower layer and that no implicit lock is taken in the unlocked ABI.
