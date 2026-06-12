# Research: sources/rust/compiler/rustc_hashes/src/lib.rs

## Purpose
This file defines fixed-size wrappers for 64-bit and 128-bit stable hash values. The wrappers discourage treating stable hashes as ordinary integers and avoid varint encoding behavior that would make encoded hash byte lengths fluctuate across compiler versions.

## Important APIs and Data Structures
`Hash64` wraps a private `u64` and exposes `ZERO`, `new`, `as_u64`, `wrapping_add`, `BitXorAssign<u64>`, `FromStableHash`, `Debug`, and `LowerHex`. `Hash128` wraps a private `u128` and exposes `new`, `truncate`, `wrapping_add`, `as_u128`, `FromStableHash`, `Debug`, `LowerHex`, and a custom `Hash` impl that hashes only the truncated 64-bit value.

## Control Flow
Construction is explicit through `new` or `FromStableHash`. `Hash64::from` takes the first half of `SipHasher128Hash`. `Hash128::from` combines two `u64` halves into one `u128`. Formatting delegates to the inner integer. The `Hash128` standard `Hash` impl writes only `truncate().as_u64()` because the value is expected to be well mixed and this supports hash maps that expect one `u64` worth of hashing.

## Dependencies
The file depends on `std::fmt`, `std::ops::BitXorAssign`, and `rustc_stable_hash::{FromStableHash, SipHasher128Hash as StableHasherHash}`.

## Integration Points
Compiler code that stores or encodes stable hashes can use these wrappers to maintain fixed-size encoding intent. The `FromStableHash` implementations connect the wrappers directly to stable hasher output.

## Risks
The private fields intentionally limit decomposition, but `as_u64` and `as_u128` still allow callers to reintroduce integer semantics. Hashing only the low 64 bits of `Hash128` assumes stable hasher output is well mixed; poor mixing would increase collision risk in standard hash maps. Any serialization impls elsewhere must preserve the fixed-size contract described here.

## Test/Build Signals
Signals include compilation against `rustc-stable-hash`, downstream encode/decode tests for fixed-size hash representation, formatting tests for debug/lower-hex output, and hash-map behavior tests where `Hash128` appears in unhash-style maps.
