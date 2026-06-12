# Research: sources/valgrind/perf/bz2.c

## Purpose
This single-file benchmark embeds a mostly complete bzip2/libbzip2 implementation plus a corruption-testing harness. For Valgrind performance testing, it exercises realistic integer-heavy code with many branches, table accesses, compression/decompression state machines, memory allocation, CRC checks, and error paths.

## Important APIs/Data Structures
The public bzip2-style interface is declared and implemented in the same file. Key APIs include `BZ2_bzCompressInit()`, `BZ2_bzCompress()`, `BZ2_bzCompressEnd()`, `BZ2_bzDecompressInit()`, `BZ2_bzDecompress()`, `BZ2_bzDecompressEnd()`, `BZ2_bzBuffToBuffCompress()`, and `BZ2_bzBuffToBuffDecompress()`. The file also contains stdio wrappers under `#ifndef BZ_NO_STDIO`, but `BZ_NO_STDIO` is defined at the top, so those wrappers are excluded in this benchmark build.

`bz_stream` is the caller-visible stream object with input/output pointers, byte counters, state pointer, and allocator callbacks. `EState` holds compression state: block arrays, frequency tables, bitstream output buffer state, CRCs, run-length state, Huffman tables, selectors, and block metadata. `DState` holds decompression state: bitstream input state, BWT inverse buffers, CRCs, selector/Huffman decode tables, output run state, and saved variables for resumable decompression.

The benchmark provides replacement utility functions from VEX-style code, including string/memory helpers and `vex_printf()`, routed through a service function pointer. `g_serviceFn()` supplies exit, putchar, malloc, and free services for the standalone executable. Large global buffers `inbuf`, `outbuf`, and `zbuf` hold the generated input, decompressed output, and compressed data.

## Control Flow
Compression initialization validates configuration, installs allocators, allocates `EState` arrays, initializes run-length state, and prepares the first block. `BZ2_bzCompress()` drives a mode machine with running, flushing, finishing, and idle states. It copies input into blocks with run-length encoding, calls `BZ2_compressBlock()` when a block fills or a finish/flush is requested, and copies generated compressed bytes to the caller's output buffer.

`BZ2_compressBlock()` finalizes block CRCs, sorts the block with `BZ2_blockSort()`, writes stream and block headers, generates move-to-front values, chooses and emits Huffman tables via `sendMTFValues()`, writes encoded block data, and writes the stream trailer for the final block.

Decompression initialization allocates `DState` and starts in the magic-header state. `BZ2_bzDecompress()` alternates between `BZ2_decompress()` for bitstream parsing and `unRLE_obuf_to_output_SMALL()` or `unRLE_obuf_to_output_FAST()` for output reconstruction. It verifies per-block CRCs and the final combined CRC before returning `BZ_STREAM_END`.

The local `main()` is the benchmark harness. It asserts one optional argument at most, treats any argument as fast verbose regression mode, initializes `serviceFn`, builds deterministic input text with `set_inbuf()`, compresses it into `zbuf`, then iterates over selected compressed-data bit positions. Each iteration flips one bit, attempts buffer-to-buffer decompression in small mode, optionally prints the error result in regression mode, validates exact round-trip output if decompression succeeds, flips the bit back, and continues. It ends by printing `all ok` and exiting through the service hook.

## Dependencies
The file includes standard allocation support, later includes `<stdio.h>`, `tests/malloc.h`, and `<assert.h>`, and uses extensive C macros. It embeds bzip2 code derived from version 1.0.x plus VEX-flavored helper code, so it does not link against an external libbz2. Allocation and output are abstracted through `serviceFn`, which `main()` binds to `g_serviceFn()`.

## Integration Points
`bz2` is a `check_PROGRAMS` target in `sources/valgrind/perf/Makefile.am`, with `bz2_CFLAGS = $(AM_CFLAGS) -Wno-inline`. The associated `bz2.vgperf` descriptor runs it as part of Valgrind performance measurement. The command-line switch behavior allows the same executable to serve both long-running performance runs with no argument and faster, more verbose correctness/regression runs with one argument.

## Risks
This is a large imported single-file program with deliberately dense macros and duplicated library layers, so small edits can disturb compression compatibility or benchmark comparability. It exercises corrupted compressed data by design; most decompression attempts should return data errors without invalid memory access. Buffer sizes are fixed around `M_BLOCK`, `M_BLOCK_OUT`, and `zbuf` capacity, so changes to `set_inbuf()` content or compression parameters must preserve those bounds. The default performance loop can run for a long time because it tests many flipped bits.

## Test/Build Signals
Startup prints the input byte count and compressed byte count. In regression mode, each selected bit flip prints the bit index and bzip2 error classification, and successful decompressions are checked byte-for-byte against `inbuf`. The final success signal is `all ok`. Failures print messages such as initial compression failure, input/output size mismatch, or byte mismatch before exiting through `serviceFn`.
