# Research: sources/rust/library/core/src/hash/sip.rs

## Purpose

`sip.rs` implements SipHash variants used by core hashing internals: deprecated public `SipHasher` using SipHash 2-4 and unstable `SipHasher13` using SipHash 1-3.

## Important APIs and Data Structures

- `SipHasher13` wraps `Hasher<Sip13Rounds>`.
- `SipHasher` wraps `SipHasher24`, which wraps `Hasher<Sip24Rounds>`.
- `Hasher<S>` stores keys, processed length, `State`, tail bytes, and tail length.
- `State` contains the four SipHash state words.
- `compress!` implements one SipHash compression round.
- `load_int_le!` and `u8to64_le` load unaligned little-endian input chunks.
- `Sip` trait abstracts compression/finalization round counts.

## Control Flow

Constructors initialize keyed state with SipHash constants. `write` accumulates bytes, completes any buffered tail to an eight-byte block, compresses full blocks, and stores the final partial tail. `finish` clones state, folds in length and tail, runs finalization rounds, and xors state words to produce the 64-bit hash.

## Dependencies

The file depends on `crate::{cmp, ptr}` and `PhantomData`, plus the parent `Hasher` trait. It uses deprecated and unstable attributes to expose only compatibility/internal APIs.

## Integration Points

`hash/mod.rs` re-exports `SipHasher` and `SipHasher13`. `SipHasher13` is used by standard-library hash map internals through unstable paths, while `SipHasher` remains for old public API compatibility.

## Risks

Unaligned byte loading uses unsafe pointer copies and unchecked indexing under tight bounds assumptions. Tail length and total length must remain consistent across incremental writes. This implementation is not for cryptographic use despite being keyed. Changing round counts changes hash outputs and can affect collection behavior.

## Test and Build Signals

Signals include known SipHash vector tests, incremental write equivalence tests, string prefix-freedom tests through `write_str`, deprecated API compatibility checks, and sanitizer/Miri coverage for unsafe byte loading.
