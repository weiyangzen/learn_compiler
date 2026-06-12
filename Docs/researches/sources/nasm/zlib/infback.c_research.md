# Research: sources/nasm/zlib/infback.c

## Purpose

`infback.c` implements zlib's callback-based raw deflate decompressor. It lets callers supply input and consume output through callbacks while using a caller-provided sliding window as the output buffer.

## Important APIs/Data Structures

- `inflateBackInit_()` validates ABI version and stream size, allocates `struct inflate_state`, records the caller-supplied window, and initializes window parameters.
- `inflateBack()` performs one complete raw deflate decode using `in_func` and `out_func` callbacks.
- `inflateBackEnd()` frees the allocated inflate state.
- `fixedtables()` attaches fixed Huffman decode tables from `inffixed.h` or builds them when `BUILDFIXED` is enabled.
- The implementation uses `struct inflate_state`, `code` decode tables, and callback types declared through `zlib.h`, `inflate.h`, `inftrees.h`, and `inffast.h`.

## Control Flow

Initialization checks `ZLIB_VERSION`, `sizeof(z_stream)`, valid `windowBits` in 8..15, and a non-null caller window. In this NASM `Z_SOLO` configuration, missing `zalloc` or `zfree` returns `Z_STREAM_ERROR` instead of installing default allocators.

`inflateBack()` resets the state to raw block decoding at `TYPE`, then loops through deflate block modes. It reads block type bits, handles stored blocks by byte-aligning and copying bytes, handles fixed blocks by selecting static decode tables, and handles dynamic blocks by reading code-length metadata, building Huffman tables with `inflate_table()`, and decoding literal/length and distance codes. When enough input and output space exist, it delegates the hot `LEN` loop to `inflate_fast()`.

Output is written into the window until full; `ROOM()` flushes that window through the caller's `out()` callback. On completion or error, leftover output is flushed and unused input is returned in `strm->next_in`/`strm->avail_in`.

## Dependencies

The file depends on `zutil.h` for allocation, memory copy, tracing, and zlib constants; `inftrees.h` for Huffman table construction; `inflate.h` for the shared inflate state machine; and `inffast.h` for the optimized decoder. It intentionally shares interfaces with `inflate.c` so optimized assembly versions of `inflate_fast()` can be reused.

## Integration Points

Public macros in `zlib.h` map `inflateBackInit()` to `inflateBackInit_()` with version and structure-size checks. Archive or gzip/zip readers can use `inflateBack()` after parsing container headers themselves, since this path expects raw deflate data without zlib or gzip wrappers.

## Risks

Callback ownership rules are strict: the caller must not mutate supplied input before the next callback or return, and must not alter the window while it is used for output. Distance checks depend on correctly maintained `whave`, `wsize`, and `left`. `BUILDFIXED` uses static mutable tables and is marked not thread-safe. Missing allocators are fatal in `Z_SOLO` builds.

## Test/Build Signals

Signals include successful raw deflate decompression through callbacks, stored/fixed/dynamic block coverage, failures for invalid block types and invalid distances, callback input starvation returning `Z_BUF_ERROR`, callback output failure returning `Z_BUF_ERROR`, and clean `inflateBackEnd()` state release.
