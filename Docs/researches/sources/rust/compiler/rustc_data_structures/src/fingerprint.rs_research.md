# Research: sources/rust/compiler/rustc_data_structures/src/fingerprint.rs

## Purpose

`fingerprint.rs` defines rustc's 128-bit stable fingerprint type, hash combination operations, byte encoding, display, and serialization support.

## Important APIs/Data Structures

- `Fingerprint(u64, u64)` is `repr(C)` and comparable/copyable.
- `FingerprintComponent` converts `Hash64` or `u64` into a component.
- Methods include `ZERO`, `new`, `to_smaller_hash`, `split`, `combine`, `combine_commutative`, `to_hex`, `to_le_bytes`, and `from_le_bytes`.
- `Hash` writes fingerprints with a specialization hook for `Unhasher`.
- `PackedFingerprint` is `repr(packed)` and serializable.
- `Encodable`, `Decodable`, `FromStableHash`, and stable hash traits connect it to rustc serialization/hashing.

## Control Flow

Fingerprints are constructed from two 64-bit components. Ordered combination multiplies each half by 3 and adds the other fingerprint's half. Commutative combination treats both halves as one `u128`, adds modulo 128 bits, and splits back. Display and hex formatting expose stable textual forms. Encoding/decoding serializes the halves, with packed wrapper conversions preserving storage compatibility.

## Dependencies

The file depends on `rustc_hashes::Hash64`, `rustc_serialize`, the crate's stable-hash utilities, `std::hash`, and `crate::unhash::Unhasher` for specialized map hashing.

## Integration Points

Fingerprints are central to stable hashing, incremental compilation keys, def-path hashes, query cache serialization, and compact hash-map indexing.

## Risks

Changing combination or byte order breaks cache compatibility and determinism. The generic `to_hex` lacks zero padding between halves, so consumers should not infer fixed width from that string. Packed representation must avoid unaligned field access hazards.

## Test/Build Signals

Signals include the commutative-combine unit test, stable hashing tests elsewhere in rustc, incremental compilation cache compatibility checks, and serialization round trips.
