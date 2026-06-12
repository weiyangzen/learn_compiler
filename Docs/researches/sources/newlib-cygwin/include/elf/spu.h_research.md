# Research: sources/newlib-cygwin/include/elf/spu.h

## Purpose
Defines SPU ELF relocation numbers, overlay program-header flag, SPU information segment type, and plugin note names.

## Important APIs/Data Structures
Exports `elf_spu_reloc_type`, including address-width relocations, high/low parts, PC-relative forms, immediate variants, PPU32/PPU64 references, and `R_SPU_ADD_PIC`. It also defines `PF_OVERLAY`, `PT_SPU_INFO`, `SPU_PLUGIN_NAME`, and `SPU_PTNOTE_SPUNAME`.

## Control Flow
No runtime code exists. A comment says `elf32-spu.c` depends on relocation values being consecutive.

## Dependencies
Includes `elf/reloc-macros.h`.

## Integration Points
SPU BFD relocation tables, overlay loader/linker behavior, plugin metadata notes, PPU/SPU interaction relocations, and readelf display depend on this header.

## Risks
Renumbering or adding gaps in the relocation enum can break `elf32-spu.c`. Overlay flags affect loader behavior, so they must survive segment processing.

## Test/Build Signals
Signals include SPU target builds, consecutive relocation table assertions, overlay segment tests, plugin note parsing, PPU relocation tests, and readelf decoding.
