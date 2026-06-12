# Research: sources/newlib-cygwin/newlib/libc/stdio/refill.c

## Purpose
Implements the stdio input-buffer refill slow path and line-buffer flushing before reads.

## Important APIs/Data Structures
Key functions are static `lflush` and `__srefill_r`. Important state includes `_r`, `_p`, `_bf`, `_ub`, `_flags`, `__SRD`, `__SEOF`, `__SERR`, `__SLBF`, and `__SNBF`.

## Control Flow
`__srefill_r` clears stale EOF, ensures the stream is in read mode, frees ungetc storage when needed, allocates a buffer if absent, flushes line-buffered output streams before reading, then calls the stream read hook into the buffer. Zero bytes marks EOF, negative reads mark error, and positive reads set `_r`/`_p` for consumers.

## Dependencies
Depends on `local.h`, errno, allocation through `__smakebuf_r`, stream walking `_fwalk_sglue`, flush support, and the stream `_read` hook.

## Integration Points
Called by getc/fread/scanf and other input paths whenever the current read buffer is empty. It coordinates with ungetc, line-buffered output, and stream mode transitions.

## Risks
Read/write mode transitions and ungetc cleanup are delicate. Flushing all line-buffered output before input is observable behavior. EOF and error flags must distinguish zero-byte reads from failures.

## Test/Build Signals
Runtime signals include reading from files and pipes, EOF, read errors, read-after-write transitions, ungetc buffers, unbuffered streams, and line-buffered stdout flushing before stdin reads.
