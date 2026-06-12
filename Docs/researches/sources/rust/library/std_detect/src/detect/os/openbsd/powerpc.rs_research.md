# Research: sources/rust/library/std_detect/src/detect/os/openbsd/powerpc.rs

## Purpose
This file implements OpenBSD PowerPC runtime feature detection using auxv masks.

## Important APIs/Data Structures
It reads `auxvec::AuxVec` and sets `Feature::altivec`, `Feature::vsx`, and `Feature::power8` using fixed HWCAP/HWCAP2 masks.

## Control Flow
`detect_features` returns mapped bits if auxv succeeds and an empty initializer otherwise.

## Dependencies
It depends on OpenBSD auxv support, `Feature`, and `cache`.

## Integration Points
`openbsd/mod.rs` selects this file for `target_arch = "powerpc64"`.

## Risks
Only a subset of PowerPC feature groups is set here. Mask drift against OpenBSD machine headers would misreport features.

## Test/Build Signals
Runtime OpenBSD PowerPC64 execution validates auxv mask mapping.
