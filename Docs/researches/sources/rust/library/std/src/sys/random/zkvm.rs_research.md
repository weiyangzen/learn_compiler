# Research: sources/rust/library/std/src/sys/random/zkvm.rs

## Purpose
Provides random bytes for zkVM targets through the platform ABI.

## Important APIs and Data Structures
Exports `fill_bytes(&mut [u8])`.

## Control Flow
Aligns the byte slice to mutable `u32` words. It fills aligned words directly with `abi::sys_rand`, then uses a small temporary `u32` buffer to cover unaligned prefix and suffix bytes.

## Dependencies
Depends on `crate::sys::pal::abi::sys_rand`.

## Integration Points
Selected by `random/mod.rs` for `target_os = "zkvm"`.

## Risks
Unaligned prefix/suffix handling must copy the correct byte ranges. The ABI is assumed to fill the requested number of words.

## Test and Build Signals
No local tests; zkVM target builds and runtime tests validate it.
