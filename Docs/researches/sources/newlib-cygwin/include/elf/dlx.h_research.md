# Research: sources/newlib-cygwin/include/elf/dlx.h

## Purpose
`elf/dlx.h` defines DLX ELF relocation numbers. The file contains separate relocation enum blocks selected by `USE_M_RELOC`.

## Important APIs/Data Structures
Both branches define `elf_dlx_reloc_type` with `R_DLX_NONE`, 16/32/64-bit relocations, relative forms, jump forms, GNU vtable relocations, and `R_DLX_max`. Under `USE_M_RELOC`, the relocation names use `R_DLX_RELOC_*`; otherwise they use the shorter `R_DLX_*` names.

## Control Flow
The only control flow is preprocessor selection on `USE_M_RELOC`. At runtime, consumers switch on whichever enum names were compiled in.

## Dependencies
It includes `elf/reloc-macros.h` and depends on build configuration for `USE_M_RELOC`.

## Integration Points
The constants connect DLX assembler/linker relocation handling with BFD's generated relocation enum and vtable relocation support.

## Risks
The conditional enum naming means source code must be compiled with the same `USE_M_RELOC` convention as the backend implementation. Name mismatches can break builds even though numeric intent is similar.

## Test/Build Signals
Useful signals include building both conditional configurations when supported, DLX relocation fixture links, jump/relative relocation range checks, and vtable relocation tests.
