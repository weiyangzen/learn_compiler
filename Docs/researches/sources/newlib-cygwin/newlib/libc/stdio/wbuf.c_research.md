# Research: sources/newlib-cygwin/newlib/libc/stdio/wbuf.c

## Purpose
`wbuf.c` implements the narrow-character slow path behind `putc`/stdio buffered output. Its job is to put one byte into a stream buffer, flush when needed, and preserve the stream state so later writes continue through the correct stdio machinery.

## Important APIs/Data Structures
`__swbuf_r(struct _reent *, int, FILE *)` is the reentrant worker and `__swbuf(int, FILE *)` is the compatibility wrapper using `_REENT`. The important data is the `FILE` write counters (`_w`, `_p`, `_bf._base`, `_bf._size`, `_lbfsize`) and flags such as `__SLBF` for line buffering.

## Control Flow
The worker initializes stdio with `CHECK_INIT`, pessimistically resets `_w` to `_lbfsize`, rejects non-writable streams through `cantwrite`, converts the character to `unsigned char`, and enforces byte orientation with `ORIENT(fp, -1)`. If the buffer is full, it calls `_fflush_r`; then it stores the byte, decrements writable space, and flushes again on full buffer or newline in a line-buffered stream.

## Dependencies
It depends on `_ansi.h`, `stdio.h`, `errno.h`, `local.h`, `fvwrite.h`, `CHECK_INIT`, `cantwrite`, `ORIENT`, and `_fflush_r`. The wrapper depends on the process/global reentrancy pointer `_REENT`.

## Integration Points
This file integrates with stdio's macro fast path: callers arrive here when a put operation cannot be satisfied by simply decrementing `_w` and writing through `_p`. It also participates in ABI compatibility because `__swbuf` remains exported for older dynamically linked applications.

## Risks
The function deliberately sets `_w` before permission checks so a longjmp or error does not leave putc believing space remains. Incorrect orientation, buffer-size, or line-buffer state can cause silent data loss or repeated EOF returns. Flush errors are propagated as `EOF` without storing or after storing depending on where the error occurs.

## Test/Build Signals
Build coverage requires normal stdio internals and the legacy `__swbuf` symbol. Runtime signals are correct flush timing for full, unbuffered, and line-buffered streams; byte-oriented streams should accept writes and wide-oriented streams should fail through `ORIENT`.
