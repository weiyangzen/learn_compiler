# Research: sources/rust/library/std_detect/src/detect/os/openbsd/auxvec.rs

## Purpose
This file reads OpenBSD ELF auxiliary vector HWCAP fields.

## Important APIs/Data Structures
`AuxVec` stores `hwcap` and `hwcap2`. `auxv` calls local `archauxv` with OpenBSD/libc auxv keys, and `archauxv` uses the platform auxv API to return a `usize`.

## Control Flow
The parser reads both HWCAP fields and returns `Ok` if either is nonzero, otherwise `Err`. Zero is used as the fallback for missing data.

## Dependencies
It depends on OpenBSD libc auxv support and target-specific availability.

## Integration Points
OpenBSD PowerPC detection consumes this module; AArch64 uses sysctl instead.

## Risks
All-zero hardware capability results are indistinguishable from API failure and disable detection.

## Test/Build Signals
OpenBSD target builds validate API availability; runtime feature checks validate returned values.
