# Research: sources/valgrind/memcheck/tests/origin5-bz2.c

## Purpose

`origin5-bz2.c` is a single-file bzip2-derived Memcheck origin-tracking workload. It compresses a large in-memory text buffer, marks one input byte undefined with `VALGRIND_MAKE_MEM_UNDEFINED`, flips compressed-stream bits, and decompresses repeatedly so undefined-origin propagation is exercised through realistic branch-heavy integer code.

## Important APIs and Data Structures

The file embeds bzip2 public/private declarations, including `bz_stream`, `EState`, `DState`, bzip2 status constants, Huffman/decompression tables, CRC helpers, block sorting state, and buffer-to-buffer APIs such as `BZ2_bzBuffToBuffCompress` and `BZ2_bzBuffToBuffDecompress`. Local support includes `serviceFn`, `g_serviceFn`, VEX-style string/printf helpers, global `inbuf`, `zbuf`, `outbuf`, and `flip_bit`.

## Control Flow

`main` installs `g_serviceFn`, fills `inbuf` with license text, marks `inbuf[10]` undefined, branches on it, compresses the input, then iterates through selected compressed bit positions. Each iteration flips one bit, tries a small-mode decompression, reports bzip2 status in regression mode, validates output when decompression succeeds, then flips the bit back.

## Dependencies

It depends on the C runtime, local `../memcheck.h`, bzip2 algorithms embedded in the same file, and a tiny service function abstraction for allocation, output, free, and exit. The bzip2 code is self-contained because `BZ_NO_STDIO` avoids normal bzip2 stdio wrappers.

## Integration Points

This test integrates with Memcheck origin tracking and performance/regression test harnesses. With a command-line argument it runs as a fast verbose correctness regression; without one it is a longer performance-style benchmark.

## Risks

The file is intentionally large and copied from bzip2/VEX code, so accidental cleanup can change instruction mix, dynamic basic-block profile, or origin propagation paths. Undefined input is deliberate; removing the branch or changing compression sizes can hide the behavior under test.

## Test and Build Signals

Useful signals are successful compilation as a standalone C test, stable `all ok` completion, expected verbose bit/status output in regression mode, and Memcheck diagnostics that attribute undefined decisions back to `inbuf[10]` rather than crashing or losing origin metadata.
