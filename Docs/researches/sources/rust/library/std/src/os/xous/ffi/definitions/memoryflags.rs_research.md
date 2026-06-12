# Research: sources/rust/library/std/src/os/xous/ffi/definitions/memoryflags.rs

## Purpose
This file defines the bitflag-like `MemoryFlags` type used by Xous memory mapping syscalls.

## Important APIs/Data Structures
`MemoryFlags` stores raw `usize` bits and exposes constants `FREE`, `RESERVE`, `R`, `W`, and `X`. It provides `bits`, `from_bits`, `is_empty`, `empty`, `all`, numeric formatting traits, and bitwise/set operations.

## Control Flow
All methods are value transformations over the raw bit field. `from_bits` rejects values above the supported four-bit range, and `Not` masks back to all supported bits.

## Dependencies
It depends only on core formatting and operator traits.

## Integration Points
`ffi.rs` passes `MemoryFlags::bits()` into `MapMemory` and `UpdateMemoryFlags` syscalls. Other Xous std code can compose permission flags with normal bit operators.

## Risks
The comment notes writable-but-not-readable memory is invalid, but `MemoryFlags` itself does not enforce that relationship. `from_bits` currently rejects `raw > 16`, which appears to allow bit 4 while `all()` and `Not` mask only bits 0..3; this boundary should be verified against the kernel ABI.

## Test/Build Signals
Unit tests should cover `from_bits`, operator behavior, `!` masking, and invalid W-without-R combinations if enforcement is added elsewhere.
