# Research: sources/rust/library/coretests/tests/hash/sip.rs

## Purpose
This file validates SipHash implementations and regression cases for Rust's legacy `SipHasher` and `SipHasher13`. It covers known vectors, architecture-dependent `usize` hashing, idempotence, byte-retention, concat-alias avoidance, and short-write behavior.

## Important APIs/Data Structures
The tests use `core::hash::{Hash, Hasher, SipHasher, SipHasher13}` and slice conversion helpers. Several tests create byte arrays or custom hash inputs to ensure distinct byte sequences cannot collide merely because of concatenation boundaries.

## Control Flow
Known vectors are hashed with fixed keys and compared to expected 64-bit values. Other tests write values in different shapes or lengths and assert that no bytes are dropped, including separate 32-bit and 64-bit `usize` cfg paths. Short-write tests feed small buffers through the hasher and verify stable finishes.

## Dependencies
The file depends on core hashing traits, deprecated SipHash types retained for compatibility, target pointer width cfgs, and slice APIs.

## Integration Points
It is included by `hash/mod.rs` and protects compatibility of hasher internals used by older code and by tests that still depend on SipHash's exact outputs.

## Risks
The key risks are accidental changes to algorithm constants, endian handling, tail-byte processing, prefix handling, and target-width-specific hashing.

## Test/Build Signals
Passing tests provide strong signals for bit-exact SipHash behavior across representative inputs and platform widths.
