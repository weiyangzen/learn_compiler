# Research: sources/newlib-cygwin/newlib/libc/stdio/wbufw.c

## Purpose
`wbufw.c` is the wide-character stdio counterpart of `wbuf.c` for writing bytes emitted by wide-character formatting/conversion routines. It keeps the same buffering behavior while requiring wide stream orientation.

## Important APIs/Data Structures
`__swbufw_r(struct _reent *, int, FILE *)` is the only public worker in this file. It manipulates the same `FILE` fields as `__swbuf_r`: `_w`, `_p`, `_bf`, `_lbfsize`, and flags such as `__SLBF`.

## Control Flow
The function initializes the stream, resets `_w`, rejects non-writable streams, narrows the byte to `unsigned char`, and calls `ORIENT(fp, 1)` to require wide orientation. It flushes if the buffer is already full, writes the byte, and flushes again when the buffer fills or a newline is written to a line-buffered stream.

## Dependencies
It includes `_ansi.h`, `stdio.h`, `errno.h`, `local.h`, and `fvwrite.h`, and uses `CHECK_INIT`, `cantwrite`, `ORIENT`, and `_fflush_r` from stdio internals.

## Integration Points
Wide formatted output and other wide stdio paths call this slow path when their byte-oriented backing buffer needs service. It shares the same `FILE` storage model as narrow stdio but protects the C stream-orientation contract.

## Risks
The main risk is confusing stream orientation: byte-oriented streams must not be written through this path. Because it writes converted bytes, failures in `_fflush_r` may surface as `EOF` after partial buffered state changes. The `_w` reset is important to avoid putc-style counter wraparound after errors.

## Test/Build Signals
Tests should cover wide-oriented line-buffered and unbuffered output, full-buffer flushing, and rejection after a stream has been byte-oriented. Build signals are successful linkage of wide stdio with `__swbufw_r`.
