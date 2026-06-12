# Research: sources/newlib-cygwin/libgloss/mips/hal/mips_excpt_boot.S

## Purpose
Boot-environment exception support for the HAL. It saves startup state, restores it when returning to boot, chains UHI exceptions to a previous boot handler, and converts 64-bit argv pointers for 32-bit ABIs.

## Important APIs/data structures
Exports `__start_ctx`, `__register_excpt_boot`, `__return_to_boot`, `__chain_uhi_excpt`, `__get_startup_BEV`, optional `__convert_argv_pointers`, and `__MIPS_UHI_BAD_POINTER`. `__start_ctx` stores Status, saved registers, IntCtl, EBASE, and chained EBASE.

## Control flow
Registration snapshots boot registers and vector base. Return disables interrupts, restores EBASE/IntCtl/Status/registers, and jumps back to boot RA. Chaining restores a saved exception context and jumps to the boot exception vector. Pointer conversion rewrites 64-bit argv arrays onto the 32-bit stack after canonicality checks.

## Dependencies
Depends on MIPS CP0 definitions, `<mips/ctx.S>`, UHI expectations, and ABI conditionals.

## Integration points
Called by `mips_excpt_register.S` and `mips_excpt_handler.c` when boot exception chaining is enabled.

## Risks
Incorrect EBASE or BEV restoration can strand the system in the wrong exception environment. Pointer conversion is endian-sensitive.

## Test/build signals
Test exception handler registration under BEV and non-BEV boot, UHI syscall chaining, return-to-boot, and O32/N32 pointer conversion from 64-bit launchers.
