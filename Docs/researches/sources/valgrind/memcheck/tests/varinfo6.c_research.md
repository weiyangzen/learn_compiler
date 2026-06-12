# Research: sources/valgrind/memcheck/tests/varinfo6.c

## Purpose

`varinfo6.c` is a large Memcheck regression test for Valgrind's variable-identification machinery under `--read-var-info=yes`. It embeds a single-file, bzip2-derived compression/decompression workload and intentionally triggers Memcheck undefined-value diagnostics from inside realistic control flow. The leading comment calls out the key target: `BZ2_decompress` contains a local variable, `i`, with many independent live ranges, so the test stresses debug-info lookup for stack variables that occupy multiple non-overlapping ranges.

The file also doubles as a realistic integer-code workload. Its main program compresses a fixed text corpus, flips selected bits in the compressed stream, attempts decompression, and validates that either decompression fails cleanly or the decompressed data matches the original.

## Important APIs/Data Structures

- `croak(void *aV)` is the test trigger. It saves the byte at an address, overwrites it with an uninitialised byte from `malloc(1)`, invokes `VALGRIND_CHECK_MEM_IS_DEFINED(a, 1)`, restores the saved byte, and frees the temporary allocation.
- `bz_stream` is the public bzip2 stream structure used by `BZ2_bzCompress*`, `BZ2_bzDecompress*`, and buffer-to-buffer wrapper APIs.
- `EState` holds compression state: block arrays, run-length state, block metadata, CRCs, bitstream output fields, Huffman code tables, selectors, and MTF frequencies.
- `DState` holds decompression state: stream state, bitstream reader fields, BWT reconstruction buffers, CRCs, mapping tables, Huffman decode tables, MTF arrays, and many `save_*` scalars used to resume the decompressor's large state machine.
- The bzip2 API surface includes `BZ2_bzCompressInit`, `BZ2_bzCompress`, `BZ2_bzCompressEnd`, `BZ2_bzDecompressInit`, `BZ2_bzDecompress`, `BZ2_bzDecompressEnd`, `BZ2_bzBuffToBuffCompress`, and `BZ2_bzBuffToBuffDecompress`.
- Local VEX-style support functions (`my_strcpy`, `my_memcpy`, `my_memmove`, `my_strcat`, `vex_strlen`, `vex_printf`, `vprintf_wrk`) avoid relying on a full libc surface in parts of the benchmark harness.
- Global buffers `inbuf`, `outbuf`, and `zbuf` provide fixed-size input, decompressed output, and compressed data storage for the final test driver.

## Control Flow

The file begins with the Memcheck-specific `croak` helper, then defines bzip2 public constants, types, private state, and the compression/decompression implementation. Compression flows through block sorting, Huffman coding, bitstream writing, run-length handling, and `BZ2_bzBuffToBuffCompress`. Decompression flows through `BZ2_bzDecompressInit`, the large resumable `BZ2_decompress(DState *s)` state machine, output un-RLE helpers, and `BZ2_bzBuffToBuffDecompress`.

The most important test path is inside `BZ2_decompress`: while decoding selectors, it calls `croak(2 + (char*)&i)`. That intentionally asks Memcheck to explain an address inside the local variable `i`, after the compiler has likely split `i` into multiple live ranges. A second `croak` call appears in the block sort path on `budget`, described by the inline comment as a check that should identify a declaration in the calling frame.

`main` hardwires `regtest = 1`, installs `g_serviceFn`, builds a deterministic input corpus with `set_inbuf`, compresses it, then iterates over selected compressed bit positions. For each bit, it flips the bit, decompresses with small-mode enabled, prints the bzip2 status, validates output when decompression succeeds, and flips the bit back. The test ends by printing `all ok` and exiting through `serviceFn`.

## Dependencies

- Standard C headers used directly include `stdio.h`, `stdlib.h`, and `assert.h`; conditional bzip2-style code can also refer to `ctype.h` and `string.h` when stdio support is enabled.
- `memcheck/memcheck.h` provides `VALGRIND_CHECK_MEM_IS_DEFINED`, making this source specific to Valgrind/Memcheck builds.
- The embedded code is mostly bzip2-derived, with VEX-style formatting/output helpers and a small service callback abstraction.
- It expects a compiler that emits useful debug information under `-g`; the file comment lists representative flags: `-Wall -g -I$prefix/include/valgrind`.

## Integration Points

- The source is a Memcheck test program and is meant to be run under Valgrind with variable info enabled, not as a general bzip2 library artifact.
- Its diagnostics integrate with Memcheck's undefined-value reporting and debug-info variable resolver. The useful signal is not merely that an error is detected, but that Memcheck identifies the correct source variable/location.
- The buffer-to-buffer bzip2 APIs provide a compact end-to-end integration path through the embedded compressor and decompressor without external files.
- `g_serviceFn` connects VEX-like helper code to host services for exit, character output, allocation, and free.

## Risks

- The file intentionally uses uninitialised memory in `croak`; running it outside Memcheck can produce undefined C behavior even though the byte is restored after the client request.
- The test is sensitive to compiler debug-info quality and optimisation/liveness decisions. Changes in GCC/Clang DWARF emission or compile flags can affect whether variable names and live ranges are reported as expected.
- The embedded bzip2 code is large and old-style C with extensive macros and state-machine `RETURN`/`GET_BITS` patterns, making accidental edits high-risk.
- Global fixed-size buffers assume the generated input and compressed output fit within `M_BLOCK` and `M_BLOCK_OUT`.
- `bzerrorstrings[-r]` relies on negative bzip2 error codes staying within the table's expected range.

## Test/Build Signals

- A successful regression-style run prints byte counts, per-bit decompression statuses, and ends with `all ok`.
- The meaningful Memcheck signal is produced by `VALGRIND_CHECK_MEM_IS_DEFINED` and should include variable-origin naming for the targeted locals when run with `--read-var-info=yes`.
- Compile signals should include clean C compilation with debug info and the Valgrind include path for `memcheck/memcheck.h`.
- Failures include assertion failures, compression failure, mismatched decompressed size/content after a nominally successful decompression, or Memcheck/debug-info errors while describing the intentionally poisoned local addresses.
