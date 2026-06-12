# Research: sources/newlib-cygwin/include/elf/moxie.h

## Purpose
Defines the compact Moxie ELF relocation namespace for BFD.

## Important APIs/Data Structures
Exports `elf_moxie_reloc_type` with `R_MOXIE_NONE`, `R_MOXIE_32`, and `R_MOXIE_PCREL10`.

## Control Flow
No runtime control flow exists.

## Dependencies
Includes `elf/reloc-macros.h`.

## Integration Points
Moxie assembler, linker, BFD relocation howtos, and readelf relocation display use this enum.

## Risks
The `PCREL10` relocation requires target-specific signed range and bit-field handling despite the otherwise small API.

## Test/Build Signals
Moxie target build success, 32-bit relocation tests, PC-relative branch range tests, and readelf relocation-name decoding are sufficient signals.
