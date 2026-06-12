# Research: sources/rust/library/std/src/sys/random/wasi.rs

## Purpose
Provides random bytes and HashMap seed values for WASI preview 2 and preview 3.

## Important APIs and Data Structures
Exports `fill_bytes` and `hashmap_random_keys`, selecting imports from `wasip2` or `wasip3` by target env.

## Control Flow
`fill_bytes` requests exactly `bytes.len()` random bytes from WASI and copies them into the destination. `hashmap_random_keys` returns the WASI insecure seed tuple.

## Dependencies
Depends on WASI random and insecure-seed interfaces.

## Integration Points
Selected by `random/mod.rs` for `target_os = "wasi"` with env p2 or p3.

## Risks
The random API returns an owned byte vector that must match the requested length. HashMap seeds intentionally use the insecure-seed interface rather than cryptographic randomness.

## Test and Build Signals
WASI p2/p3 builds validate imports; runtime tests should verify random calls succeed.
