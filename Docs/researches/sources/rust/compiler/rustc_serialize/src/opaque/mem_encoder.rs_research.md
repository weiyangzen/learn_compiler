# Research: sources/rust/compiler/rustc_serialize/src/opaque/mem_encoder.rs

## Purpose
This file provides an in-memory counterpart to `FileEncoder`. It encodes opaque binary data into a `Vec<u8>` for cases where memory-backed output is needed and the caller does not need file buffering or the file-end magic suffix.

## Important APIs/Data Structures
`MemEncoder` contains public `data: Vec<u8>`. It exposes `new`, `position`, `finish`, `write_with`, and `write_array`. It implements `Encoder` for the same primitive set as `FileEncoder`, specializes `Encodable<MemEncoder>` for `[u8]`, and implements fixed-size encoding for `IntEncodedWithFixedSize`.

## Control Flow
`write_with` reserves `N` bytes, obtains a writable array at the vector tail using unsafe pointer manipulation, initializes that array to zero, lets the visitor write up to `N` bytes, validates the returned count, and extends the vector length. Primitive encoder methods call either LEB128 helpers or direct little-endian byte writes. `finish` consumes the encoder and returns the accumulated byte vector.

## Dependencies
The file depends on `opaque::IntEncodedWithFixedSize`, the public `Encodable` and `Encoder` traits, and local LEB128 write functions. It relies on `Vec` allocation guarantees after `reserve` and uses unsafe `set_len`.

## Integration Points
It shares the same encoding contract as `FileEncoder` for primitive values and byte slices, allowing users to encode opaque data without touching the filesystem. The fixed-size integer implementation mirrors `opaque.rs`, which is important when offsets or patchable positions are shared between memory and file encoders.

## Risks
Unsafe vector tail writes require `reserve(N)` to provide enough capacity and the visitor count to stay within bounds. Unlike `FileEncoder::finish`, `MemEncoder::finish` does not append `MAGIC_END_BYTES`; callers that intend to decode with `MemDecoder::new` must provide compatible framing elsewhere. The public `data` field permits external mutation that can desynchronize expected format.

## Test/Build Signals
There are no direct tests in this file. Indirect signals come from compilation of the shared `Encoder` implementations and from consumers that compare memory-backed opaque output with file-backed or decoder behavior.
