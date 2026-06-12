# Research: sources/rust/library/std/src/sys/random/solid.rs

## Purpose
Provides random bytes for SOLID ASP3.

## Important APIs and Data Structures
Exports `fill_bytes(&mut [u8])`.

## Control Flow
Calls `abi::SOLID_RNG_SampleRandomBytes` and asserts the result is zero.

## Dependencies
Depends on `crate::sys::pal::abi`.

## Integration Points
Selected by `random/mod.rs` for `target_os = "solid_asp3"`.

## Risks
Nonzero ABI result panics. ABI signature and result convention must remain aligned.

## Test and Build Signals
No local tests; target builds validate symbols.
