# Research: sources/newlib-cygwin/libgloss/mips/hal/mips_sync_cache.c

## Purpose
Synchronizes the instruction cache over a virtual address range using the MIPS `synci` mechanism.

## Important APIs/data structures
Exports `mips_sync_icache(vaddr_t kva, size_t n)`. Uses `mips_synci_step`, `mips_synci`, and `mips_sync`.

## Control flow
The function returns for nonpositive lengths or if `mips_synci_step()` returns zero. Otherwise it synchronizes memory, aligns start/end addresses to the synci step, issues `synci` for each step in the range, and synchronizes again.

## Dependencies
Depends on internal `cache.h` and HAL-provided synci helpers.

## Integration points
Used after code generation or vector patching, including `_mips_intpatch`.

## Risks
Correctness depends on the reported synci step. The loop includes both boundary lines for unaligned ranges, which is intended but relies on power-of-two step values.

## Test/build signals
Runtime test by modifying executable code or interrupt vectors, calling `mips_sync_icache`, and confirming the CPU executes the new instructions.
