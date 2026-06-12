# Research: sources/newlib-cygwin/include/elf/vax.h

## Purpose
Defines VAX-specific ELF relocation numbers and processor flags for BFD. The constants describe how VAX ELF objects encode direct, PC-relative, GOT/PLT, and dynamic relocations.

## Important APIs/Data Structures
`elf_vax_reloc_type` enumerates `R_VAX_NONE`, direct 8/16/32-bit relocations, PC-relative variants, `R_VAX_GOT32`, `R_VAX_PLT32`, dynamic relocation types, and GNU vtable extensions. ELF `e_flags` bits include `EF_VAX_NONPIC`, `EF_VAX_DFLOAT`, and `EF_VAX_GFLOAT`.

## Control Flow
The file has no execution path. Relocation macro expansion creates enum values, and consuming tools branch on those values when applying relocations or validating object flags.

## Dependencies
Depends on `elf/reloc-macros.h` and generic ELF header definitions supplied by BFD consumers.

## Integration Points
Used by VAX BFD back-end code, assemblers that emit relocation records, linkers handling PIC/non-PIC and floating-point mode flags, and display tools that name relocations.

## Risks
`e_flags` bits communicate code-generation assumptions. Ignoring D-float/G-float indicators or non-PIC status can allow incompatible objects to link. Numeric relocation values are ABI and must remain fixed.

## Test/Build Signals
Compiler/build success for VAX ELF support, relocation decoding tests, and linker tests for PC-relative, GOT/PLT, and dynamic relocation records are the main signals.
