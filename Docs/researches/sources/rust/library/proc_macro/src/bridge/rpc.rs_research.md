# Research: sources/rust/library/proc_macro/src/bridge/rpc.rs

## Purpose
Implements the compact binary serialization layer for proc_macro bridge messages and panic payload transfer.

## Important APIs/Data Structures
Defines traits `Encode<S>` and `Decode<'a, 's, S>`, macro `rpc_encode_decode!` for little-endian scalars, structs, and enums, primitive impls for `()`, `u8`, `u32`, `usize`, `bool`, `NonZero<u32>`, tuples, `&str`, `String`, `Vec<T>`, and enum `PanicMessage` with `StaticStr`, `String`, and `Unknown`.

## Control Flow
Encoding appends bytes to `Buffer`; decoding consumes from the front of an input byte slice by advancing the slice reference. Strings encode length then bytes. Enums encode a `u8` tag followed by variant payload. Panic payloads are simplified to string-like forms when crossing the bridge and reconstructed into boxed panic payloads on the other side.

## Dependencies
Depends on `Buffer`, `std::io::Write`, `std::any::Any`, little-endian numeric encoding, and `NonZero<u32>` validation.

## Integration Points
Used by every proc_macro bridge API request and response, including generated protocol structs from `mod.rs`, handle encoding, and client/server panic propagation.

## Risks
Decoders assume trusted, well-formed buffers and use unchecked slicing/unreachable branches for invalid tags. Client and server must agree exactly on field order, endian format, and enum tag order. Unknown panic payloads lose original type information.

## Test/Build Signals
Proc_macro bridge round-trips are the practical tests. Serialization bugs surface as decode panics, wrong API tags, corrupted token trees, or lost panic messages during macro expansion.
