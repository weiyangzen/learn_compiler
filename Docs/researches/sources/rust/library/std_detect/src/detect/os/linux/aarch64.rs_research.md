# Research: sources/rust/library/std_detect/src/detect/os/linux/aarch64.rs

## Purpose
This file implements AArch64 runtime feature detection on Linux and Android using ELF auxv HWCAP/HWCAP2 bits.

## Important APIs/Data Structures
`AtHwcap` is a structured boolean view of AArch64 HWCAP and HWCAP2 fields. `impl From<auxvec::AuxVec>` parses bit positions. `AtHwcap::cache` converts those booleans into `cache::Initializer` bits with LLVM-style feature dependencies.

## Control Flow
`detect_features` optionally detects Android Exynos 9810 quirks, reads auxv, converts to `AtHwcap`, and caches features. The cache method handles dependency chains for ASIMD, crypto, SVE/SVE2, SME/SME2, FP8, RCPC, LSE, PAC, and many newer FEAT_* entries.

## Dependencies
It depends on Linux `auxvec`, the `bit` helper, `Feature`, `cache`, Android system property APIs under Android, and target pointer width for HWCAP2 high bits.

## Integration Points
`linux/mod.rs` selects this module on AArch64. `aarch64/tests.rs` tests auxv parsing and HWCAP2 absence behavior.

## Risks
Feature dependency rules are complex and must stay aligned with Linux HWCAP definitions and LLVM feature implications. Android Exynos handling intentionally restricts feature exposure to avoid unsound big/little ISA reporting.

## Test/Build Signals
The adjacent AArch64 tests using fixture auxv files validate parser behavior; runtime Linux/Android execution validates actual feature detection.
