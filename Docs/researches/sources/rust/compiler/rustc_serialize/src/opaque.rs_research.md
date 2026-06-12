# Research: sources/rust/compiler/rustc_serialize/src/opaque.rs

## Purpose
This file implements rustc's opaque binary file encoder and in-memory decoder. It provides buffered file output, framed byte streams ending in `MAGIC_END_BYTES`, efficient raw-byte handling, and fixed-size integer support for places where offsets must remain patchable.

## Important APIs/Data Structures
`FileEncoder` owns a 64 KiB buffer, a file handle, delayed I/O result state, output path, and debug-only finished flag. `FileEncodeResult` reports final byte count or `(PathBuf, io::Error)`. `MAGIC_END_BYTES` marks completed streams. `MemDecoder<'a>` wraps raw pointers for start/current/end cursor movement over a suffix-checked byte slice. `IntEncodedWithFixedSize` encodes a `u64` in exactly eight bytes.

## Control Flow
`FileEncoder::new` opens the target for read/write, truncating existing contents. Writes go through `write_all`, `write_with`, or `write_array`: small writes copy into the buffer; cold paths flush or write directly for oversized slices. `finish` appends the magic suffix, flushes, marks debug completion, and returns any delayed I/O error. `MemDecoder::new` strips the magic suffix and initializes pointers at the requested position. Decoder methods read bytes, arrays, raw slices, or temporarily move with `with_position`, panicking on exhaustion.

## Dependencies
The file depends on `std::fs::File`, `std::io::Write`, pointer/range/path types, `DebugStrictAdd`, local `leb128` functions, and the core `Encoder`, `Decoder`, `Encodable`, and `Decodable` traits. It uses unsafe pointer and slice operations in hot decoder and encoder paths.

## Integration Points
`FileEncoder` implements `Encoder` and is the file-backed opaque writer for compiler metadata-like artifacts. `MemDecoder` implements `Decoder` and is the matching reader for serialized bytes. Specialized implementations for `[u8]`, `Vec<u8>`, and `IntEncodedWithFixedSize` override generic element-by-element behavior for performance and fixed-layout needs.

## Risks
The debug-only `Drop` assertion requires `finish` to be called; missed calls panic in debug builds. Unsafe buffer and pointer operations rely on invariants about `buffered`, `current`, and stream suffixes. Decoding malformed data panics rather than returning errors. The delayed-error strategy means encoding can continue after a write failure, so callers must check `finish`.

## Test/Build Signals
`opaque/tests.rs` round-trips primitives, strings, options, structs, enums, collections, tuples, boxed data, and interior-mutability wrappers through `FileEncoder` and `MemDecoder`. LEB128 tests also exercise `MemDecoder` cursor behavior. Build signals include successful trait implementations for file-backed opaque encoding.
