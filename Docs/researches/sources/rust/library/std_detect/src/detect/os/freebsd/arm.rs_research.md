# Research: sources/rust/library/std_detect/src/detect/os/freebsd/arm.rs

## Purpose
This file implements ARM runtime feature detection on FreeBSD using ELF auxiliary vector hardware capability masks.

## Important APIs/Data Structures
It defines FreeBSD ARM HWCAP constants for NEON and HWCAP2 constants for AES, PMULL, SHA1, SHA2, and CRC32. `detect_features` returns a `cache::Initializer`.

## Control Flow
The detector reads auxv via `auxvec::auxv`. If successful, it sets feature bits for NEON, PMULL, CRC, AES, and SHA2, where SHA2 requires both SHA1 and SHA2 HWCAP2 bits. On failure it returns an empty initializer.

## Dependencies
It depends on `freebsd/auxvec.rs`, `Feature`, and `cache`.

## Integration Points
`freebsd/mod.rs` selects this module for `target_arch = "arm"`.

## Risks
The constants must match FreeBSD `machine/elf.h`. Auxv absence or zero values result in conservative false negatives.

## Test/Build Signals
FreeBSD ARM target builds validate wiring; runtime HWCAP behavior is the primary signal.
