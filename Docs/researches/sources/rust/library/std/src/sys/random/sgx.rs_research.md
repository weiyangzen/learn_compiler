# Research: sources/rust/library/std/src/sys/random/sgx.rs

## Purpose
Generates random bytes for Fortanix SGX using x86_64 RDRAND intrinsics.

## Important APIs and Data Structures
Exports `fill_bytes`. Internal helpers `rdrand64`, `rdrand32`, and `rdrand16` retry up to `RETRIES = 10`.

## Control Flow
`fill_bytes` fills aligned 8-byte chunks with `rdrand64`, then 4-byte chunks, 2-byte chunks, and a final byte from `rdrand16` if needed. Each helper panics after repeated intrinsic failure.

## Dependencies
Depends on `crate::arch::x86_64` RDRAND intrinsics.

## Integration Points
Selected by `random/mod.rs` for Fortanix SGX.

## Risks
Assumes RDRAND is available and trusted in the SGX environment. Repeated transient failures panic.

## Test and Build Signals
Build coverage on SGX target is required; no local tests are included.
