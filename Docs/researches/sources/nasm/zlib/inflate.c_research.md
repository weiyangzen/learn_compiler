# Research: sources/nasm/zlib/inflate.c

## Purpose

`inflate.c` implements zlib's primary streaming decompressor for zlib-wrapped, gzip-wrapped, and raw deflate streams. It owns stream initialization, reset, decompression, dictionary handling, synchronization, copying, validation controls, and teardown.

## Important APIs/Data Structures

- `inflateInit_()` and `inflateInit2_()` allocate and configure `struct inflate_state`.
- `inflate()` drives the decompression state machine.
- `inflateResetKeep()`, `inflateReset()`, and `inflateReset2()` reset state and wrapper/window configuration.
- `inflatePrime()`, `inflateSetDictionary()`, `inflateGetDictionary()`, `inflateGetHeader()`, `inflateSync()`, `inflateSyncPoint()`, `inflateCopy()`, `inflateUndermine()`, `inflateValidate()`, `inflateMark()`, and `inflateCodesUsed()` expose advanced control and diagnostics.
- `updatewindow()` maintains the sliding dictionary window.
- The core state is `struct inflate_state` from `inflate.h`, with Huffman tables from `inftrees.h`.

## Control Flow

Initialization validates the zlib ABI version and stream size, requires valid allocators in this `Z_SOLO` configuration, allocates state, and delegates wrapper/window interpretation to `inflateReset2()`.

`inflate()` validates pointers, loads stream fields into locals, then loops on `state->mode`. Header modes parse raw, zlib, or gzip headers, optionally collecting gzip metadata and validating header CRC. Block modes decode stored, fixed, or dynamic deflate blocks. Dynamic blocks read code-length descriptions, build code tables with `inflate_table()`, then decode literals, lengths, distances, and matches. When enough input and output are present, the `LEN` mode delegates to `inflate_fast()`.

Trailer modes validate Adler-32 or CRC-32 checks and gzip length. The common leave path restores local state to `z_stream`, updates total counters, updates check values, records `data_type` block-position metadata, updates the sliding window, and returns `Z_OK`, `Z_STREAM_END`, `Z_NEED_DICT`, `Z_BUF_ERROR`, or an error code.

## Dependencies

The file depends on `zutil.h` for allocation, memory, checks, constants, and tracing; `inftrees.h` for `code` and `inflate_table()`; `inflate.h` for the internal state machine; `inffast.h` for the optimized decode loop; and checksum functions declared by `zlib.h`.

## Integration Points

Public macros in `zlib.h` route `inflateInit()` and `inflateInit2()` through the versioned entry points here. `gz*`, `uncompress`, archive readers, and any zlib consumer use this file through the `z_stream` API. `inflateCopy()` supports random-access indexing, `inflateSync()` supports partial recovery, and `inflateGetHeader()` integrates gzip metadata extraction.

## Risks

This is a dense state machine with many fallthroughs; changing mode transitions can break streaming boundaries, flush behavior, or error recovery. `Z_SOLO` means callers cannot rely on default `malloc`/`free` installation. Window allocation is deferred and must stay synchronized with `wbits`, `whave`, and `wnext`. Wrapper flags combine format selection and validation enablement, so changes to `wrap` handling can silently disable checksum checks.

## Test/Build Signals

Strong signals include decompression tests for zlib, gzip, raw deflate, stored/fixed/dynamic blocks, split input/output buffers, `Z_BLOCK` and `Z_TREES`, preset dictionaries, gzip header capture, checksum failures, invalid Huffman tables, `inflateSync()` recovery, `inflateCopy()` continuation, and builds with/without `GUNZIP`, `BUILDFIXED`, and strict distance checking.
