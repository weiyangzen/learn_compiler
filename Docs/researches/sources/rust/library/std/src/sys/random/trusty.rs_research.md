# Research: sources/rust/library/std/src/sys/random/trusty.rs

## Purpose
Provides random bytes on Trusty OS.

## Important APIs and Data Structures
Exports `fill_bytes` and declares external `trusty_rng_secure_rand`.

## Control Flow
`fill_bytes` delegates the slice pointer and length to `trusty_rng_secure_rand`.

## Dependencies
Depends on Trusty C ABI and libc `size_t`.

## Integration Points
Selected by `random/mod.rs` for `target_os = "trusty"`.

## Risks
The call has no visible Rust error path, so failures would need to be handled by the platform function itself.

## Test and Build Signals
No local tests; target builds validate linkage.
