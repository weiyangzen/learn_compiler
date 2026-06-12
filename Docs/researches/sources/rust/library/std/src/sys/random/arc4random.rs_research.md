# Research: sources/rust/library/std/src/sys/random/arc4random.rs

## Purpose
Uses `arc4random_buf` as a cryptographically secure random byte source on Unix targets where it is available and preferred.

## Important APIs and Data Structures
Exports `fill_bytes(&mut [u8])`. Some targets use libc's declaration, while Haiku, illumos, Solaris, and Vita declare the symbol locally.

## Control Flow
`fill_bytes` calls `arc4random_buf` once with the destination pointer and length.

## Dependencies
Depends on libc or platform-specific external `arc4random_buf`; Haiku links `libbsd`.

## Integration Points
Selected by `random/mod.rs` for BSD-like and several other Unix targets. HashMap keys use the shared `hashmap_random_keys` fallback unless the target overrides it.

## Risks
Assumes `arc4random_buf` is non-failing. Availability is target-cfg-sensitive and manual declarations must match platform ABI.

## Test and Build Signals
No local tests; target builds validate symbol availability and linkage.
