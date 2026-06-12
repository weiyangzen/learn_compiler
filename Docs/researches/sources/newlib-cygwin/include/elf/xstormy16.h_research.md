# Research: sources/newlib-cygwin/include/elf/xstormy16.h

## Purpose
Defines XStormy16 ELF relocation numbers and address-space discriminator masks. It supports BFD and linker handling for a target with separate instruction and data spaces.

## Important APIs/Data Structures
`elf_xstormy16_reloc_type` includes direct 8/16/32-bit relocations, PC-relative variants, 12-bit relative relocation, 24-bit relocation, `FPTR16`, LO/HI split relocations, and GNU vtable extensions. `XSTORMY16_DATA_MASK/VALUE` and `XSTORMY16_INSN_MASK/VALUE` distinguish data-space and instruction-space symbols in linked images.

## Control Flow
The file is declarative. Consumers test relocation enum values and address-mask predicates when classifying symbols or applying relocation formulas.

## Dependencies
Depends on `elf/reloc-macros.h`; semantic use depends on linker script conventions referenced by the file comments.

## Integration Points
Used by XStormy16 BFD back ends, linker scripts/emulations, relocation display tools, and code/data pointer classification logic.

## Risks
Misclassifying instruction vs data addresses can produce invalid function/data pointers. The `FPTR16` and 12-bit relative relocations are target-specific and must not be treated as generic 16-bit values.

## Test/Build Signals
Useful signals are target builds, relocation tests for direct/PC-relative/split forms, and linked-image tests that verify instruction/data address masks match linker-script placement.
