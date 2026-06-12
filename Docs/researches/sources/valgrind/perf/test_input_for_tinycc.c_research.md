# Research: sources/valgrind/perf/test_input_for_tinycc.c

## Purpose

`test_input_for_tinycc.c` is a large preprocessed C input used as a compiler stress/test fixture, apparently targeting TinyCC or Valgrind's compiler-related performance tests. Most of the file consists of expanded libc declarations and embedded bzip2/libbzip2 implementation code. The final harness compresses a generated input buffer, flips selected bits in the compressed stream, and verifies that decompression either rejects the damaged data or exactly reproduces the original input.

## Important APIs/Data Structures

- `bz_stream`: bzip2 stream structure used by compression and decompression APIs.
- `EState` and `DState`: encoder and decoder state structures for block sorting, bitstream handling, Huffman coding, CRC tracking, and decompression state.
- Public bzip2-style entry points: `BZ2_bzCompressInit`, `BZ2_bzCompress`, `BZ2_bzCompressEnd`, `BZ2_bzDecompressInit`, `BZ2_bzDecompress`, `BZ2_bzDecompressEnd`, `BZ2_bzBuffToBuffCompress`, and `BZ2_bzBuffToBuffDecompress`.
- Sorting and coding helpers: `BZ2_blockSort`, `fallbackSort`, `mainSort`, `BZ2_hbMakeCodeLengths`, `BZ2_hbAssignCodes`, `BZ2_hbCreateDecodeTables`, `generateMTFValues`, and `sendMTFValues`.
- Runtime shim:
  - `HWord`, `HChar`, `Int`, `UInt`, `Long`, and `ULong` provide local scalar aliases.
  - `serviceFn` abstracts exit, character output, allocation, and free.
  - `g_serviceFn` maps service calls to libc `exit`, `putchar`, `malloc`, and `free`.
  - `vex_printf`, `vex_strlen`, `vex_streq`, and string helpers provide lightweight output/string support.
- Global buffers: `inbuf[1000000]`, `outbuf[2000000]`, and `zbuf[1000000 + 600 + 1000000 / 100]`.
- Harness helpers: `set_inbuf()` builds the input text, and `flip_bit(int bit)` toggles one bit in `zbuf`.

## Control Flow

The file starts with preprocessed declarations and type definitions, then defines bzip2 structures and helper routines. Compression flow initializes encoder state, sorts blocks, generates move-to-front values, assigns Huffman code lengths/codes, and writes a bzip2 bitstream. Decompression flow parses the bitstream through a saved-state state machine, reconstructs Huffman decode tables, rebuilds block data, and verifies CRC-like state.

The final `main` installs `g_serviceFn`, fills `inbuf`, computes `nIn`, and compresses the input into `zbuf` with block size `9`, verbosity `3`, and work factor `30`. It then iterates over selected bit positions in the compressed payload, flipping one bit, attempting decompression into `outbuf`, and flipping the bit back. Decompression failures are accepted. Successful decompressions must have the original length and byte-for-byte content; otherwise the harness prints an error and exits through `serviceFn`. If all selected corruptions are handled, it prints `all ok` and exits.

## Dependencies

Although the source is mostly self-contained after preprocessing, it still declares and uses libc services including `exit`, `putchar`, `malloc`, `free`, and assertion failure support. The embedded code assumes C integer sizes checked by `bz_config_ok`: `int` is 4 bytes, `short` is 2 bytes, and `char` is 1 byte.

## Integration Points

The file integrates as an input program for a C compiler/performance test rather than as a reusable library source. Its bzip2 APIs are internal to this single translation unit, and `serviceFn` is the harness boundary for output, allocation, deallocation, and termination. Expected stdout includes input size, compressed size, possible `really ok!` messages when corrupted streams still round-trip, and final `all ok`.

## Risks

Because this is preprocessed code, it is large, noisy, and sensitive to compiler support for GNU-style attributes, inline forms, and expanded libc declarations. The harness mutates compressed data intentionally, so nonzero decompression returns are not failures. The embedded global buffers are large. The source also contains long string literals assembled into `inbuf`, so changes to `set_inbuf` affect compression ratios, selected bit coverage, and expected runtime.

## Test/Build Signals

A successful run reaches `all ok` and exits via `serviceFn(0, 0)`. Build success is itself a meaningful signal for TinyCC-style parser/codegen coverage because the file includes many declarations, attributes, large functions, nested control flow, switch-state decompression logic, and bzip2 compression/decompression algorithms.
