# Research: sources/newlib-cygwin/include/elf/nios2.h

## Purpose
Defines Altera Nios II ELF relocation numbers, GP-relative section flag, and dynamic tag for the global pointer.

## Important APIs/Data Structures
Exports `elf_nios2_reloc_type`, including signed/unsigned immediates, PC-relative branches, call encodings, cache/immediate fields, high/low/adjusted halves, BFD internal width relocations, GP-relative, GNU vtable, jump/call relaxation markers, GOT/CALL/GOTOFF/PCREL forms, TLS relocations, dynamic copy/glob-dat/jump-slot/relative, and an illegal sentinel. Also defines `SHF_NIOS2_GPREL` and `DT_NIOS2_GP`.

## Control Flow
No runtime code exists. A comment states that relocation order must match `elf_nios2_howto_table_rel`, making enum order part of the implementation contract.

## Dependencies
Includes `elf/reloc-macros.h`.

## Integration Points
Nios II BFD relocation lookup tables, assembler, linker relaxation, GP-relative placement, TLS lowering, dynamic linking, and readelf use this header.

## Risks
Reordering values can break table-based lookup even if numeric values remain visible. The `R_NIOS2_ILLEGAL` sentinel should not be treated as a valid relocation to apply.

## Test/Build Signals
Signals include Nios II target builds, relocation table/order tests, GP dynamic tag tests, GP-relative section tests, TLS tests, and readelf decoding.
