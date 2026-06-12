# Research: sources/rust/compiler/rustc_serialize/src/serialize.rs

## Purpose
This file defines rustc's serialization abstraction: encoder/decoder traits plus `Encodable` and `Decodable` implementations for primitive and common standard/container types. It is intentionally infallible on the decode side and uses delayed error handling on the encode side for performance.

## Important APIs/Data Structures
`Encoder` defines emit methods for integer types, booleans, chars, strings, byte strings, and raw bytes. `Decoder` defines matching read methods plus `peek_byte` and `position`. `Encodable<S>` and `Decodable<D>` are the derivable traits used throughout compiler data structures. Constants `STR_SENTINEL` and `BYTE_STR_SENTINEL` terminate strings and byte strings. Implementations cover primitives, never type, `NonZero<u32>`, `str`, `String`, unit, `PhantomData`, slices, arrays, vectors, `Cow`, `Option`, `Result`, tuples up to 12 elements, paths, `Cell`, `RefCell`, `Rc`, `Arc`, `Box`, `SmallVec`, `ThinVec`, `VecDeque`, maps/sets, `indexmap` collections, and fixed hash types.

## Control Flow
Primitive impls delegate directly to encoder/decoder methods. Sequence encoders emit length before elements; sequence decoders read length and collect decoded elements. `Option` and `Result` use one-byte discriminants and panic on unknown discriminants. Strings encode length, raw UTF-8 bytes, and a sentinel; decoding asserts the sentinel then uses unchecked UTF-8 conversion. Map and set decoders collect key/value or element streams into the target container.

## Dependencies
The file uses standard collection, path, ownership, and marker types plus `rustc_hashes::{Hash64, Hash128}`, `smallvec`, `thin_vec`, and `indexmap`. It requires specialization for default slice/vector implementations and `PointeeSized` support for trait bounds.

## Integration Points
`rustc_serialize::lib.rs` re-exports the traits from this file. `opaque.rs` and `opaque/mem_encoder.rs` provide concrete trait implementations. `rustc_macros` derive macros generate calls to these traits for compiler data structures. Downstream metadata and incremental-cache code rely on the exact container and sentinel formats defined here.

## Risks
Decoding generally panics on malformed data instead of returning recoverable errors. `read_str` trusts the sentinel enough to skip UTF-8 validation, so desynchronization or crafted data can trigger undefined assumptions. HashMap and HashSet encode in iteration order, so callers must not depend on deterministic byte output unless the hasher/container order is stable in context. Adding or changing impls can alter compiler metadata format.

## Test/Build Signals
`opaque/tests.rs` exercises many implementations through file-backed round trips. Build success validates specialization-heavy blanket impls and derive macro compatibility. Additional confidence comes from consumers that serialize metadata, incremental state, and hashes using these traits.
