# Research: sources/newlib-cygwin/include/elf/microblaze.h

## Purpose
Defines Xilinx MicroBlaze ELF relocation numbers, small-data anchor names, and a processor-specific no-read section flag.

## Important APIs/Data Structures
Exports `elf_microblaze_reloc_type`, covering absolute and PC-relative 32/64-bit relocations, low halves, special symbol-operation relocations, GNU vtable markers, GOT/PLT/GOTOFF/dynamic relocations, and TLS relocations. It also defines `RO_SDA_ANCHOR_NAME`, `RW_SDA_ANCHOR_NAME`, and `SHF_MICROBLAZE_NOREAD`.

## Control Flow
No runtime flow exists.

## Dependencies
Includes `elf/reloc-macros.h`.

## Integration Points
MicroBlaze linker scripts and small-data layout use the anchor names. BFD relocation tables, dynamic linker support, and section flag handling consume the relocation and flag definitions.

## Risks
Several relocation names encode 64-bit instruction sequences rather than 64-bit data objects; target relocation code must apply them correctly. Anchor-name changes would break linker script and ABI expectations.

## Test/Build Signals
Signals include MicroBlaze target builds, small-data anchor resolution, GOT/PLT and TLS link tests, relocation-name decoding, and no-read section flag preservation.
