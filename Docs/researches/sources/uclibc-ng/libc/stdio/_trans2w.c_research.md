# Research: sources/uclibc-ng/libc/stdio/_trans2w.c

## Purpose
Handles transition of a stream into writing mode and optionally narrow/wide orientation.

## Important APIs/Data Structures
`__stdio_trans2w` or `__stdio_trans2w_o` returns `0` on success or `EOF` after setting error/errno.

## Control Flow
It validates orientation, rejects read-only streams, optionally seeks to synchronize buffered reads before writing, clears read/ungot state, marks writing, and enables putc buffering for narrow full-buffered streams.

## Dependencies
Depends on `_stdio.h`, `fseek`, EBADF, and optional wchar orientation flags.

## Integration Points
Called by `vfprintf`, `_wfwrite`, putc/fwrite paths, and any output operation entering write mode.

## Risks
Buffered read-to-write synchronization is fragile, especially for append streams and ungot characters.

## Test/Build Signals
Tests should cover read/write update stream transitions, append behavior, orientation conflicts, read-only errors, and EOF read state.
