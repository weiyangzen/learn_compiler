# Research: sources/rust/library/std_detect/src/detect/bit.rs

## Purpose
This utility module provides a small bit-test helper used by OS backends when decoding hardware capability bitfields.

## Important APIs/Data Structures
- `pub(crate) fn test(x: usize, bit: u32) -> bool` returns whether `x` has the requested bit set.
- A debug assertion checks that `bit < usize::BITS`.

## Control Flow
The function shifts `1` by the bit index, masks the input value, and compares the result against zero.

## Dependencies
It depends only on core integer operations and debug assertions. Many Linux OS modules call it while mapping auxvec or hwprobe values to `Feature` bits.

## Integration Points
This helper is used by `linux/aarch64.rs`, `linux/arm.rs`, `linux/loongarch.rs`, `linux/mips.rs`, `linux/riscv.rs`, and `linux/s390x.rs` to decode platform bitfields.

## Risks
The function assumes callers pass valid bit indices for `usize`; out-of-range shifts are guarded only by debug assertions. Backends reading 64-bit capability fields on 32-bit targets must avoid testing unsupported high bits.

## Test/Build Signals
There is no direct test in this file. Build coverage comes from all OS backends that call it, and debug builds can catch invalid bit indices.
