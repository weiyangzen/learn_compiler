# Research: sources/rust/library/coretests/benches/hash/sip.rs

## Purpose

Benchmarks SipHasher throughput for strings, primitive integers, and byte slices of several lengths.

## Important APIs and Data Structures

Important helpers are `hash_bytes`, `hash_with`, and `hash`. The benchmark APIs exercise `core::hash::{Hash, Hasher, SipHasher, SipHasher13}` with unkeyed and keyed construction.

## Control Flow

`hash_bytes` writes a raw byte slice into a hasher and finishes it. `hash_with` hashes a `Hash` value into a supplied hasher. `hash` uses `SipHasher::new`. Benchmarks construct inputs, call these helpers inside `Bencher::iter`, and black-box the result.

## Dependencies

Depends on `core::hash::*`, `test::{Bencher, black_box}`, and SipHasher constructors.

## Integration Points

Included through `hash/mod.rs`. These benches cover hash implementations used by standard collections and hashable primitives, although the file itself only measures core hashing APIs.

## Risks

SipHasher choice and constructor names may change as hash internals evolve. Fixed small inputs can favor length-specific fast paths and should not be generalized to all hashing workloads.

## Test and Build Signals

Build signal is successful access to SipHasher APIs. Runtime signal is benchmark output for under/equal/over eight-byte strings, long strings, u32/u64 values, keyed hashing, and byte slices from 4 to 128 bytes.
