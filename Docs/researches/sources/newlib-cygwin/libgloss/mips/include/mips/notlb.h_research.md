# Research: sources/newlib-cygwin/libgloss/mips/include/mips/notlb.h

## Purpose
Defines common no-TLB or direct-mapped MIPS memory-region constants and address translation helpers.

## Important APIs/Data Structures
Defines `ROM_BASE`, `KSEG0_BASE`, `KSEG1_BASE`, `KSEG0_SIZE`, `KSEG1_SIZE`, `RVEC_BASE`, `KVA_TO_PA`, `PA_TO_KVA0`, `PA_TO_KVA1`, `KVA0_TO_KVA1`, and `KVA1_TO_KVA0`. In C mode it defines `paddr_t` and `vaddr_t` if not already defined.

## Control Flow
Assembler and C modes receive equivalent constants with syntax adjusted for each language. `ROM_BASE` can be overridden before inclusion.

## Dependencies
Has no external includes. It depends on standard MIPS KSEG address conventions and compiler/assembler mode.

## Integration Points
Included by `m32tlb.h` and `m64tlb.h` so TLB-aware code still has direct-mapped address helpers.

## Risks
The constants are 32-bit KSEG mappings; they are not a complete virtual-memory model for all MIPS64 or platform-specific segment layouts. The translation macros do no validation of input ranges.

## Test/Build Signals
Preprocess in assembler and C modes. Simple tests can verify KSEG0/KSEG1-to-physical conversions for known addresses.
