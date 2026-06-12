# Research: sources/nasm/zlib/inflate.h

## Purpose

`inflate.h` defines zlib's private inflate state machine and persistent decompression state. It is explicitly internal and not part of the application-facing API.

## Important APIs/Data Structures

- `inflate_mode` enumerates all modes used between `inflate()` calls, from wrapper parsing (`HEAD`, `FLAGS`, `DICTID`) through block decoding (`TYPE`, `STORED`, `TABLE`, `LEN`, `MATCH`, `LIT`) to terminal/error modes (`CHECK`, `DONE`, `BAD`, `MEM`, `SYNC`).
- `struct inflate_state` stores stream backpointer, wrapper flags, checksum state, gzip header target, sliding window metadata, bit accumulator, copy/match fields, Huffman table pointers, dynamic table work arrays, and diagnostics such as `back` and `was`.
- `GUNZIP` is enabled unless `NO_GZIP` is defined.

## Control Flow

The header documents the intended mode transitions for header processing, deflate block reading, code decoding, and trailer validation. `inflate.c` and `infback.c` persist these modes across calls or callbacks so streaming can pause when input or output is exhausted.

## Dependencies

The structure uses `z_streamp`, `gz_headerp`, and `code`, so includers must provide `zlib.h` and `inftrees.h` definitions. It also depends on `ENOUGH` from `inftrees.h` to size the embedded decode-table storage.

## Integration Points

`inflate.c`, `infback.c`, and `inffast.c` all share this state definition. Public `z_stream.state` points at this structure through the opaque `struct internal_state` type, and advanced APIs such as `inflateMark()`, `inflateCodesUsed()`, and dictionary operations inspect or mutate specific fields.

## Risks

Any layout or semantic change affects all inflate variants and possibly ABI assumptions around `z_stream.state`. The `codes[ENOUGH]`, `lens[320]`, and `work[288]` sizes must match deflate format limits and table builder assumptions. Mode enum values include a nonzero sentinel start value, so range checks in `inflateStateCheck()` depend on valid ordering.

## Test/Build Signals

Build signals include clean compilation of `inflate.c`, `infback.c`, and `inffast.c` after any state change. Runtime signals include streaming pause/resume across all documented modes, gzip-enabled and `NO_GZIP` builds, and successful dynamic Huffman table construction within the embedded buffers.
