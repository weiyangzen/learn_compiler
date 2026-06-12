# Research: sources/rust/compiler/rustc_data_structures/src/packed.rs

## Purpose
This module defines `Pu128`, a packed 128-bit integer wrapper used to reduce structure size while preserving ergonomic conversion, formatting, hashing, and serialization support.

## Important APIs/Data Structures
`Pu128(pub u128)` is `#[repr(packed(8))]` and derives copy/clone/debug/hash/comparison traits. It exposes `get`, `From<u128>`, `From<Pu128>`, comparisons with raw `u128`, `Display`, `UpperHex`, `StableHash`, and rustc serialization traits.

## Control Flow
Methods copy `self.0` into a temporary expression before comparing, formatting, hashing, or encoding. This avoids creating references to a potentially under-aligned packed field.

## Dependencies
The module depends on `rustc_serialize` traits and `crate::stable_hash`.

## Integration Points
Compiler structures that need compact fingerprints or 128-bit fields can use `Pu128` while retaining stable hashing and encoding compatibility.

## Risks
Packed fields are easy to misuse by taking references to inner data. This file is careful internally, but external direct tuple-field access could still require caution.

## Test/Build Signals
No local unit tests are present; compile-time checks validate trait implementations and packed-field access patterns.
