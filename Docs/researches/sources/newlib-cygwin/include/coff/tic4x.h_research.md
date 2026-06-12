# Research: sources/newlib-cygwin/include/coff/tic4x.h

## Purpose
`coff/tic4x.h` specializes the shared TI COFF layer for Texas Instruments TMS320C4x and C3x-family TI COFF objects. It supplies the target identity, byte size, architecture, default COFF version, and machine-selection hooks consumed by `coff/ti.h`.

## Important APIs/Data Structures
The key macros are `TIC4X_TARGET_ID`, `TI_TARGET_ID`, `OCTETS_PER_BYTE_POWER`, `HOWTO_BANK`, `TICOFF_TARGET_ARCH`, `TICOFF_DEFAULT_MAGIC`, `TICOFF_TARGET_MACHINE_GET`, and `TICOFF_TARGET_MACHINE_SET`. Including `coff/ti.h` then exposes the actual TI COFF external headers, symbols, sections, and relocations.

## Control Flow
This header's macro flow configures `ti.h` before inclusion. `TICOFF_TARGET_MACHINE_GET` tests `F_VERS` to distinguish `bfd_mach_tic4x` from `bfd_mach_tic3x`, and `TICOFF_TARGET_MACHINE_SET` sets `F_VERS` when writing C4x output.

## Dependencies
It depends on BFD architecture constants `bfd_arch_tic4x`, `bfd_mach_tic4x`, `bfd_mach_tic3x`, and `F_VERS` from the shared TI COFF definitions.

## Integration Points
The file integrates target-specific C4x/C3x selection with shared TI COFF parsing, assembler output, linker relocation bank variants, and BFD machine metadata.

## Risks
`OCTETS_PER_BYTE_POWER` is 2, so sizes are scaled by four octets per target byte in `ti.h`; any consumer assuming 8-bit bytes will produce wrong section lengths. Machine selection is encoded in file flags, so flag masking mistakes can silently select C3x behavior for C4x objects.

## Test/Build Signals
Good signals include C4x and C3x object round trips, checks that `F_VERS` toggles the BFD machine, and relocation tests that cover banked howtos offset by `HOWTO_BANK`.
