# Research: sources/valgrind/coregrind/m_debuginfo/tinfl.c

## Purpose

`tinfl.c` provides a compact inflate-only decompressor for Valgrind's debuginfo code. It is a Valgrind-adapted subset of miniz that can decode raw deflate streams or zlib streams with header parsing and Adler-32 validation. The implementation exposes both a resumable low-level coroutine and higher-level memory/callback helpers.

## Important APIs and Data Structures

- Public flags are `TINFL_FLAG_PARSE_ZLIB_HEADER`, `TINFL_FLAG_HAS_MORE_INPUT`, `TINFL_FLAG_USING_NON_WRAPPING_OUTPUT_BUF`, and `TINFL_FLAG_COMPUTE_ADLER32`.
- Public statuses are `TINFL_STATUS_BAD_PARAM`, `TINFL_STATUS_ADLER32_MISMATCH`, `TINFL_STATUS_FAILED`, `TINFL_STATUS_DONE`, `TINFL_STATUS_NEEDS_MORE_INPUT`, and `TINFL_STATUS_HAS_MORE_OUTPUT`.
- Public helper APIs are `tinfl_decompress_mem_to_heap()`, `tinfl_decompress_mem_to_mem()`, and `tinfl_decompress_mem_to_callback()`.
- The core API is `tinfl_decompress()`, which accepts input/output slices, updates consumed/produced sizes, and can suspend/resume through the decompressor state.
- `tinfl_decompressor` stores coroutine state, bit buffer, zlib header/checksum fields, Huffman tables, raw block header bytes, and temporary code-length storage.
- `tinfl_huff_table` stores code sizes, a fast lookup table, and a fallback tree for longer Huffman codes.
- Macros such as `TINFL_CR_RETURN`, `TINFL_GET_BYTE`, `TINFL_GET_BITS`, and `TINFL_HUFF_DECODE` implement the resumable parser and bitstream/Huffman operations.

## Control Flow

Callers initialize a `tinfl_decompressor` with `tinfl_init()`, then call `tinfl_decompress()` until it returns done, needs more input, has more output, or a negative failure status. The coroutine starts by validating the zlib header when requested, then repeatedly reads deflate blocks until the final block bit is set.

For stored blocks, the code aligns to a byte boundary, validates `LEN` versus one's-complement `NLEN`, and copies bytes directly to the output, suspending if input or output is exhausted. For fixed-Huffman blocks, it initializes the standard literal/length and distance code sizes. For dynamic-Huffman blocks, it reads table sizes, decodes the code-length alphabet, expands repeat codes into `m_len_codes`, then builds literal/length and distance Huffman tables.

The main compressed-data loop decodes literals directly to output until it sees an end-of-block symbol or a length/distance pair. Length/distance pairs copy from prior output using either a wrapping dictionary buffer or a non-wrapping full-output buffer, depending on flags. Optimized paths use unaligned little-endian loads on x86/amd64 and 64-bit bit buffers on 64-bit builds.

At common exit, the function writes back coroutine state, consumed input size, produced output size, and optionally updates Adler-32 over newly produced bytes. For parsed zlib streams, final status becomes `TINFL_STATUS_ADLER32_MISMATCH` if the computed checksum does not match the stream trailer.

The high-level helpers wrap this primitive. `tinfl_decompress_mem_to_heap()` repeatedly grows an output allocation with `VG_(realloc)()`. `tinfl_decompress_mem_to_mem()` performs a one-shot full-buffer decode and returns failure as `(SizeT)-1`. `tinfl_decompress_mem_to_callback()` decodes into a 32 KiB dictionary and flushes produced bytes through a caller callback.

## Dependencies

The file depends only on Valgrind basics for fixed-width types in the header portion, and on Valgrind malloc/free plus libc base helpers in the implementation portion. Standard memory operations are routed through `VG_(memcpy)()` and `VG_(memset)()`, and allocation uses `VG_(malloc)()`, `VG_(realloc)()`, and `VG_(free)()`. Architecture and endian preprocessor symbols control unaligned loads and bit-buffer width.

## Integration Points

This is a self-contained decompression utility intended for other debuginfo readers that need to inflate compressed debug sections or streams. It does not call the storage layer directly. Its integration contract is the miniz-like API: callers supply compressed bytes, output buffers or callbacks, and flags indicating raw deflate versus zlib framing and wrapping versus non-wrapping output.

## Risks

- The low-level function is macro-heavy coroutine code; state labels are encoded as numeric case values, so edits can easily break resumability.
- The implementation trusts the caller to provide a power-of-two wrapping output buffer unless the non-wrapping flag is set; invalid combinations return `TINFL_STATUS_BAD_PARAM`.
- Several paths use pointer arithmetic and optimized unaligned loads. These are guarded by architecture and endian checks but remain sensitive to buffer-boundary logic.
- Deflate error handling often returns a permanent failure state through `TINFL_CR_RETURN_FOREVER()`, so a failed decompressor instance should not be reused except by reinitializing it.
- `tinfl_decompress_mem_to_heap()` can allocate increasingly large buffers for highly expanding inputs; callers need to treat compressed data as untrusted.
- Header parsing pads missing final input bytes with zero when `TINFL_FLAG_HAS_MORE_INPUT` is clear in some bit-fetch paths, matching the inherited miniz behavior but making malformed-input boundaries subtle.

## Test and Build Signals

Build signals include successful compilation with and without 64-bit word size, little-endian unaligned-load support, and non-x86 fallback reads. Runtime tests should cover raw deflate and zlib streams, stored/fixed/dynamic blocks, multi-call decompression with `NEEDS_MORE_INPUT` and `HAS_MORE_OUTPUT`, callback flushing across the 32 KiB dictionary boundary, Adler-32 mismatch detection, invalid zlib headers, invalid Huffman tables, bad stored-block complements, too-small output buffers, and invalid wrapping-buffer sizes.
