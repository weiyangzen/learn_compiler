# Research: sources/newlib-cygwin/include/elf/metag.h

## Purpose
Defines Meta architecture ELF relocation numbers for BFD.

## Important APIs/Data Structures
Exports `elf_metag_reloc_type`. Relocations cover high/low address pieces, 32-bit absolute, branch and get/set offsets, backward-compatible register operand forms, offset-to-GOT forms, relative 8/16-bit forms, GNU vtable markers, PIC/GOT/PLT/dynamic forms, and TLS GD/LDM/LDO/IE/LE/module/offset forms.

## Control Flow
No runtime flow exists. Relocation numeric groups document ABI families and compatibility ranges.

## Dependencies
Includes `elf/reloc-macros.h`.

## Integration Points
Meta assembler, linker, BFD relocation howtos, TLS handling, dynamic relocation support, and readelf display consume this enum.

## Risks
Backward-compatible register relocation names must retain their old numbers. TLS and PIC relocations have many similar names; target code must map them to the correct code-generation model.

## Test/Build Signals
Meta target builds, relocation-name decoding, backward-compatibility object tests, PIC/GOT/PLT link tests, and TLS model tests are useful signals.
