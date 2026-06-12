# Research: sources/newlib-cygwin/newlib/libc/stdio/rewind.c

## Purpose
Resets a stream to the beginning and clears error/EOF state.

## Important APIs/Data Structures
`_rewind_r` and `rewind`; uses `_fseek_r` and `clearerr`.

## Control Flow
The reentrant function seeks to offset zero with `SEEK_SET` and then clears stream indicators. The public function passes `_REENT`.

## Dependencies
Depends on fseek implementation and stream error/EOF indicator manipulation.

## Integration Points
Provides the public rewind API as a small composition of seek plus clearerr.

## Risks
C semantics ignore the seek result in `rewind`, so errors are only visible through stream state/errno. Clearing indicators after failed seek is intentional but easy to misread.

## Test/Build Signals
Tests should cover regular files, non-seekable streams, EOF clearing, and error indicator behavior.
