# Research: sources/newlib-cygwin/libgloss/mips/boot/corecheck_predef.S

## Purpose
Boot-time validation of predefined MIPS core configuration values.

## Important APIs/Data Structures
Defines `__core_check`. Uses `predef.h` values such as `C0_CONFIG*_VALUE`, watch register values, `C0_CMGCRBASE_VALUE`, and `GCR_L2_CONFIG_VALUE`, plus masks for read-only fields.

## Control Flow
For each predefined config/watch value, reads the live CP0 or GCR field, masks to read-only/expected bits, compares against the predefined value, and branches to a UHI boot-failure report on mismatch. Returns normally if all checks pass.

## Dependencies
Depends on MIPS CP0 registers, CM3 GCR definitions, `predef.h`, and UHI debug breakpoint operation `sdbbp 1` with operation code 23.

## Integration Points
Used by boot flows that rely on statically generated predefined cache/core constants; guards against running with mismatched hardware.

## Risks
Incorrect `predef.h` data causes deliberate boot failure. Hardware variants with different RO fields must keep masks accurate.

## Test/Build Signals
Boot with matching predefs returns from `__core_check`; mismatched config should trigger UHI reason 2.
