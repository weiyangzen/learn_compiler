# Research: sources/rust/library/std_detect/src/detect/os/linux/arm.rs

## Purpose
This file implements ARM runtime feature detection on Linux using auxv HWCAP fields.

## Important APIs/Data Structures
It reads `auxvec::AuxVec` and maps HWCAP/HWCAP2 bits to `Feature::neon`, `pmull`, `crc`, `aes`, `sha2`, `i8mm`, and `dotprod`.

## Control Flow
`detect_features` initializes an empty cache, reads auxv, sets features based on bit tests, and returns empty on auxv failure. SHA2 requires both SHA1 and SHA2 bits.

## Dependencies
It depends on Linux auxv parsing, the shared bit helper, `Feature`, and `cache`.

## Integration Points
`linux/mod.rs` selects this module for `target_arch = "arm"`.

## Risks
HWCAP bit positions must match Linux ARM UAPI. Auxv fallback failures produce conservative false negatives.

## Test/Build Signals
Linux ARM auxv fixture tests in `auxvec/tests.rs` indirectly validate auxv parsing; runtime ARM tests validate feature bits.
