# Research: sources/rust/library/std_detect/src/detect/os/freebsd/powerpc.rs

## Purpose
This file implements FreeBSD PowerPC feature detection using auxv masks.

## Important APIs/Data Structures
It uses `auxvec::AuxVec` and sets `Feature::altivec`, `Feature::vsx`, and `Feature::power8` from HWCAP/HWCAP2 masks.

## Control Flow
`detect_features` reads auxv, tests fixed masks, sets corresponding cache bits, and returns an empty initializer if auxv cannot be read.

## Dependencies
It depends on FreeBSD auxv support plus `Feature` and `cache`.

## Integration Points
`freebsd/mod.rs` selects this module for `target_arch = "powerpc64"` even though the file name is `powerpc.rs`.

## Risks
The detector currently sets only the base `power8` group bit on FreeBSD, not all Power8 subfeatures listed by the arch declaration.

## Test/Build Signals
Runtime feature detection on FreeBSD PowerPC64 validates the masks.
