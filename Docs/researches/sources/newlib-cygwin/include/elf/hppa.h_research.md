# Research: sources/newlib-cygwin/include/elf/hppa.h

## Purpose
Defines the HPPA/PARISC ELF ABI contract for BFD: e_flags architecture bits, PARISC-specific section indices/types/flags, symbol type, and a large RELA-only relocation namespace.

## Important APIs/Data Structures
Key definitions include `EF_PARISC_*`, `EFA_PARISC_*`, `SHN_PARISC_*`, `SHT_PARISC_*`, `SHF_PARISC_*`, `STT_PARISC_MILLI`, and `elf_hppa_reloc_type`. Relocations cover direct, PC-relative, DP-relative, DLT, base-relative, PLABEL, TLS, segment-relative, copy/jump-slot, and many compatibility forms; the enum is typedefed as `elf_hppa_reloc_type`.

## Control Flow
There is no executable code. Linker control is encoded in relocation expressions and comments, especially addend-carried argument relocation information and base-relative state established by `R_PARISC_SETBASE`.

## Dependencies
Includes `elf/reloc-macros.h` and depends on ELF common constants such as `SHN_LORESERVE`, `SHT_LOPROC`, and processor-specific ranges.

## Integration Points
Used by HPPA ELF assemblers, BFD reloc handlers, linker stub generation, unwind/debug section handling, and readelf relocation-name decoding.

## Risks
HPPA uses RELA relocations only, so REL-style assumptions are wrong. Several relocation comments describe stateful or overflow-sensitive behavior, and argument relocation data packed into addends can be lost if generic code treats addends as plain constants.

## Test/Build Signals
Build signals include HPPA target compilation plus relocation-name generation. Behavioral tests should assemble/link objects with function calls, PLABELs, DP/DLT references, TLS, unwind sections, and verify readelf relocation decoding and linker overflow diagnostics.
