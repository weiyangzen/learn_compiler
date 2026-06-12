# Research: sources/rust/library/std_detect/src/detect/os/aarch64.rs

## Purpose
This file implements AArch64 feature detection for OSes that expose privileged system registers to userspace by trapping/emulating `mrs`.

## Important APIs/Data Structures
It uses inline `asm!` to read `ID_AA64ISAR0_EL1`, `ID_AA64ISAR1_EL1`, `ID_AA64MMFR2_EL1`, and `ID_AA64PFR0_EL1`. `parse_system_registers` maps register fields into a `cache::Initializer` using `Feature` enum bits. `bits_shift` extracts inclusive bit ranges.

## Control Flow
`detect_features` reads the registers and delegates parsing. `parse_system_registers` conditionally enables features such as PMULL, LSE, CRC, FP, FP16, ASIMD, AES, SHA2, RDM, DotProd, SVE, PAC, RCPC, and LSE2 from register field thresholds.

## Dependencies
It depends on `core::arch::asm`, `crate::detect::Feature`, and `cache::Initializer`.

## Integration Points
FreeBSD AArch64 reuses this detector directly, and OpenBSD reuses `parse_system_registers` after reading equivalent values through `sysctl`.

## Risks
Running on an OS that does not trap/emulate `mrs` can raise SIGILL. Field thresholds must match ARM architectural register definitions.

## Test/Build Signals
Platform builds and OS-specific AArch64 tests validate parsing. Direct testing depends on target OS support for userspace register access.
