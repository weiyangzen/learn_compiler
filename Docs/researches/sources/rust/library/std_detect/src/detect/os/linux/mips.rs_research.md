# Research: sources/rust/library/std_detect/src/detect/os/linux/mips.rs

## Purpose
This file implements Linux MIPS/MIPS64 runtime feature detection for MSA.

## Important APIs/Data Structures
It reads `auxvec::AuxVec` and tests HWCAP bit 1 to set `Feature::msa`.

## Control Flow
`detect_features` returns an empty initializer unless auxv succeeds, in which case it sets MSA if the bit is present.

## Dependencies
It depends on Linux auxv parsing, `bit::test`, `Feature`, and `cache`.

## Integration Points
`linux/mod.rs` selects this module for both `mips` and `mips64` targets.

## Risks
Auxv HWCAP can be missing under some QEMU MIPS environments, causing conservative false negatives.

## Test/Build Signals
MIPS Linux runtime execution validates the single HWCAP mapping.
