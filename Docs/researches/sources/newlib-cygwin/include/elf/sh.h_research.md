# Research: sources/newlib-cygwin/include/elf/sh.h

## Purpose
Defines SuperH ELF machine flags, FDPIC/PIC flags, SH5 symbol/section flags, BFD machine mapping table, and a broad relocation namespace.

## Important APIs/Data Structures
Exports `EF_SH_*` machine values, `EF_SH_BFD_TABLE` mapping ELF flags to BFD machine identifiers, `EF_SH_PIC`, `EF_SH_FDPIC`, `STO_SH5_ISA32`, `SHF_SH5_ISA32`, `SHF_SH5_ISA32_MIXED`, `SHT_SH5_CR_SORTED`, and `STT_DATALABEL`. The `elf_sh_reloc_type` enum includes classic SuperH relocations, loop/switch/relaxation markers, invalid gaps, TLS, GOT/PLT/dynamic, FDPIC function descriptor, SHmedia code and immediate relocations, and 64-bit forms.

## Control Flow
No runtime code exists, but `EF_SH_BFD_TABLE` is a macro data table consumed by target code. `FAKE_RELOC` entries preserve invalid ranges.

## Dependencies
Includes `elf/reloc-macros.h` and assumes BFD machine constants where `EF_SH_BFD_TABLE` is expanded.

## Integration Points
SH assembler/linker relocation handling, target machine selection, FDPIC support, SH5 mixed ISA handling, TLS, relaxation, and readelf display depend on this header.

## Risks
Machine flag mapping must stay synchronized with BFD architecture names. Invalid relocation ranges and relaxation markers can be mishandled by dense-table consumers. FDPIC function descriptor relocations require specialized dynamic semantics.

## Test/Build Signals
Signals include SH target builds, machine flag mapping tests, SH5 mixed ISA tests, relaxation/switch relocation tests, FDPIC link tests, TLS tests, and readelf decoding.
