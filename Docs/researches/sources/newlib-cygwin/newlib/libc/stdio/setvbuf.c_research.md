# Research: sources/newlib-cygwin/newlib/libc/stdio/setvbuf.c

## Purpose
Implements explicit stdio buffering mode and buffer selection for a stream.

## Important APIs/Data Structures
`setvbuf`; uses `__swhatbuf_r`, `__sinit`, `_fflush_r`, `_free_r`, buffer flags `__SNBF`, `__SLBF`, `__SMBF`, `__SMOD`, and stream fields `_bf`, `_p`, `_r`, `_w`, `_lbfsize`.

## Control Flow
The function validates mode, initializes stdio, locks the stream, rejects impossible state, flushes current output, frees owned buffers, then installs unbuffered, caller-provided, or malloc-managed buffering and updates stream flags and counters.

## Dependencies
Depends on `local.h`, allocation, flush support, default buffer sizing via `__swhatbuf_r`, and private `FILE` layout.

## Integration Points
Central buffer-configuration API used directly by public callers and indirectly by `setbuf`, `setbuffer`, and `setlinebuf`.

## Risks
Changing buffers after I/O is constrained and state-heavy. Incorrect flag/counter updates can break future reads/writes; freeing caller buffers would be a serious ownership bug.

## Test/Build Signals
Runtime signals include all buffering modes, custom and allocated buffers, invalid modes, calls after I/O, flush failures, and line-buffer behavior.
