# Research: sources/newlib-cygwin/include/elf/epiphany.h

## Purpose
`elf/epiphany.h` defines Adapteva Epiphany ELF relocation numbers for BFD.

## Important APIs/Data Structures
The `elf_epiphany_reloc_type` enum includes no relocation, 8/16/32-bit signed and unsigned forms, PC-relative forms, high/low 16-bit address forms, GP-relative, GOT, PLT, copy/glob-dat/jump-slot/relative dynamic relocations, GNU vtable relocations, and `R_EPIPHANY_max`.

## Control Flow
There is no function logic. The relocation declarations expand through `elf/reloc-macros.h`, then target code switches on generated constants.

## Dependencies
It includes `elf/reloc-macros.h` and depends on Epiphany relocation howtos and dynamic-linker conventions implemented elsewhere.

## Integration Points
The header integrates Epiphany assembler/linker support, GOT/PLT generation, dynamic relocation emission, GP-relative addressing, and vtable relocation handling.

## Risks
Signed and unsigned relocation variants have different overflow expectations. High/low address relocations must be paired correctly by code generation and linker relaxation.

## Test/Build Signals
Signals include Epiphany target builds, signed/unsigned relocation overflow fixtures, GOT/PLT dynamic relocation tests, GP-relative cases, and vtable relocation checks.
