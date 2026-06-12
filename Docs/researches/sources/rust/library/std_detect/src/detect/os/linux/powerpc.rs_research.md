# Research: sources/rust/library/std_detect/src/detect/os/linux/powerpc.rs

## Purpose
This file implements Linux PowerPC/PowerPC64 feature detection using auxv HWCAP masks.

## Important APIs/Data Structures
It reads `auxvec::AuxVec` and sets `altivec`, `vsx`, Power8 group features, and Power9 group features from HWCAP/HWCAP2 masks.

## Control Flow
On successful auxv read, fixed masks are tested. Power8 and Power9 group booleans are expanded to the corresponding base and subfeature cache bits. Failure returns an empty initializer.

## Dependencies
It depends on Linux auxv, `Feature`, and `cache`.

## Integration Points
`linux/mod.rs` selects this module for both `powerpc` and `powerpc64`.

## Risks
PowerPC uses masks rather than bit indexes, unlike many other detectors. Incorrect constants would affect multiple grouped features.

## Test/Build Signals
PowerPC Linux runtime feature checks validate the HWCAP/HWCAP2 mapping.
