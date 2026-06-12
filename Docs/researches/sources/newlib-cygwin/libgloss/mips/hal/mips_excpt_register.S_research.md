# Research: sources/newlib-cygwin/libgloss/mips/hal/mips_excpt_register.S

## Purpose
Registers the HAL exception entry at EBASE and prepares CP0 state for vectored exception and interrupt handling.

## Important APIs/data structures
Exports `__first_boot` and weak `__register_excpt_handler`. Uses external `__excpt_ebase`, `__isr_vec_space`, optional `__register_excpt_boot`, and CP0 Status, Config3, EBASE, IntCtl, and Cause.

## Control flow
The routine snapshots initial Status, forces BEV to allow EBASE changes, optionally calls boot-state registration, clears `__first_boot`, enables microMIPS ISA-on-exception when needed, writes EBASE with write gate, configures vector spacing for VINT/VEIC, sets Cause IV, and returns a new Status value with interrupts enabled when safe.

## Dependencies
Depends on MIPS CP0 feature bits and linker-defined exception base/vector spacing symbols.

## Integration points
Called early by `hal/crt0.S` when present. Pairs with exception entry and boot chaining code.

## Risks
Wrong vector spacing without VINT/VEIC disables interrupt enabling. EBASE write-gate behavior may vary by hardware, and masked EBASE bits can cause vectors to land incorrectly.

## Test/build signals
Inspect EBASE and IntCtl after startup, test with VINT, VEIC, and non-vectored targets, and confirm `__first_boot` no longer redirects TLB vector entry to `_start`.
