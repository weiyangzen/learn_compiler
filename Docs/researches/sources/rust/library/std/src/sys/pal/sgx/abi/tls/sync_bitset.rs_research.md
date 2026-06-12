# Research: sources/rust/library/std/src/sys/pal/sgx/abi/tls/sync_bitset.rs

## Purpose
Provides the small synchronized bitset used to allocate SGX TLS keys.

## Important APIs/Data Structures
`SyncBitset([Atomic<usize>; TLS_KEYS_BITSET_SIZE])` stores atomic bit words. `SYNC_BITSET_INIT` initializes two zero words for 128 keys on 64-bit targets. `SyncBitsetIter` iterates set bit indices.

## Control Flow
`get` loads a word and masks a bit. `clear` clears a bit with `fetch_and`. `set` scans for an unset bit, then uses `compare_exchange` to claim it and returns the global bit index. `iter` snapshots words lazily and advances through set bits using `trailing_zeros`.

## Dependencies
Depends on TLS constants, atomics, iterator adapters, and slice iterators.

## Integration Points
Used only by `tls/mod.rs` to track allocated TLS keys and iterate keys with destructors.

## Risks
The iterator is explicitly not atomic and can observe concurrent changes inconsistently. `SYNC_BITSET_INIT` is hard-coded to two words, matching the current 128-key/64-bit constants. `Iterator::next` uses `64` as a sentinel, so it assumes 64-bit `usize`.

## Test/Build Signals
Sibling tests validate iteration, set, get, and clear for representative bit patterns including indices 63, 64, and 127.
