# Research: sources/rust/library/std/src/sys/random/uefi.rs

## Purpose
Provides random bytes in UEFI environments using EFI RNG protocol when available, with x86/x86_64 RDRAND fallback.

## Important APIs and Data Structures
Exports `fill_bytes`. Internal modules are `rng_protocol` and cfg-gated `rdrand`. `rdrand` uses `LazyLock<bool>` to cache a CPUID/self-test decision.

## Control Flow
`fill_bytes` returns immediately for empty slices, tries `rng_protocol::fill_bytes`, then tries `rdrand::fill_bytes` on x86 targets, and panics if neither succeeds. The RNG protocol path locates handles, opens the protocol, and calls `get_rng`. The RDRAND path checks CPU support, rejects older AMD families with known suspend issues, runs a self-test, then fills aligned words and tails.

## Dependencies
Uses `r_efi` RNG protocol definitions, UEFI helper functions, x86 CPUID and RDRAND intrinsics, and `LazyLock`.

## Integration Points
Selected by `random/mod.rs` for UEFI targets.

## Risks
UEFI systems may lack RNG protocol, and RDRAND may be absent or unreliable. The fallback has careful CPU filtering, but non-x86 systems without RNG protocol panic.

## Test and Build Signals
No local tests; UEFI target builds and hardware/runtime tests are required for confidence.
