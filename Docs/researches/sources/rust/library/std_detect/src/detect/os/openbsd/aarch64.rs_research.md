# Research: sources/rust/library/std_detect/src/detect/os/openbsd/aarch64.rs

## Purpose
This file implements OpenBSD AArch64 runtime feature detection by reading system-register values through `sysctl`.

## Important APIs/Data Structures
It defines OpenBSD `CTL_MACHDEP` MIB constants for `ID_AA64ISAR0`, `ID_AA64ISAR1`, `ID_AA64MMFR2`, and `ID_AA64PFR0`. `sysctl64` safely returns an optional `u64`.

## Control Flow
`detect_features` reads supported registers, defaulting unavailable ISAR/MMFR registers to zero but preserving `PFR0` as `Option` because zero can mean FP/ASIMD available. It then delegates to `crate::detect::aarch64::parse_system_registers`.

## Dependencies
It depends on `libc::sysctl`, `MaybeUninit`, raw pointers, and the shared AArch64 register parser.

## Integration Points
`openbsd/mod.rs` selects this detector for AArch64 OpenBSD.

## Risks
Older OpenBSD releases may not expose all registers. Treating PFR0 incorrectly would invert FP/ASIMD availability.

## Test/Build Signals
OpenBSD AArch64 target builds and runtime checks validate sysctl integration.
