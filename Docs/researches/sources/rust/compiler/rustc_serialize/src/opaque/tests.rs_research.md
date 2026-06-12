# Research: sources/rust/compiler/rustc_serialize/src/opaque/tests.rs

## Purpose
This file validates end-to-end opaque serialization by writing values with `FileEncoder`, reading the generated file into memory, and decoding with `MemDecoder`. It covers primitive values, derived structs/enums, collections, tuples, boxed slices, and interior mutability wrappers.

## Important APIs/Data Structures
`Struct` and `Enum` derive `Encodable_NoContext` and `Decodable_NoContext` to exercise derive-generated implementations. `check_round_trip` is the core helper: it takes values implementing `Encodable<FileEncoder>` and `Decodable<MemDecoder>`, encodes all values into a temporary file, finishes the encoder, reads bytes, then decodes and compares each value.

## Control Flow
Each test builds representative values, passes them to `check_round_trip`, and relies on `assert_eq!` to catch mismatches. Numeric tests include boundaries for most integer widths. String and char tests include non-ASCII values. Collection tests populate vectors and hash maps with ranges of values, while later tests cover tuples, unit-like structs, `Box<[bool]>`, `Cell`, and `RefCell`.

## Dependencies
The tests depend on `tempfile`, filesystem reads, `rustc_macros` derive macros, `FileEncoder`, `MemDecoder`, and the public serialization traits. Collection tests use standard `HashMap`.

## Integration Points
These tests are the primary compatibility signal between `serialize.rs` trait implementations, `opaque.rs` file encoding/decoding, LEB128 integer encoding, derive macros, and specialized byte handling.

## Risks
The tests focus on successful round trips and do not exercise corrupted streams, missing magic suffixes, write failures, or decoder exhaustion diagnostics. Hash map iteration order is not asserted as stable across encodings because the same map is encoded and decoded structurally.

## Test/Build Signals
Passing this suite indicates that the opaque file format can round-trip the covered standard and derived types through `FileEncoder::finish` and `MemDecoder::new`. Build success also validates derive macro compatibility with the public `Encodable` and `Decodable` traits.
