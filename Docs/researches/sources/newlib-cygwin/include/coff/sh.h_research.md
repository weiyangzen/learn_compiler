# Research: sources/newlib-cygwin/include/coff/sh.h

## Purpose
`coff/sh.h` defines Renesas SH COFF and SH PE/COFF details. It provides magic numbers, PE defaults, relocation record variants, and SH relocation type constants.

## Important APIs/Data Structures
Important constants include `SH_ARCH_MAGIC_BIG`, `SH_ARCH_MAGIC_LITTLE`, `SH_ARCH_MAGIC_WINCE`, `SH_PE_MAGIC`, `SHBADMAG`, NT defaults, `RELOC`, `RELSZ`, and relocation types such as `R_SH_UNUSED`, `R_SH_IMM32CE`, `R_SH_PCREL8`, plus many additional `R_SH_*` values later in the file. `external_reloc` is 16 bytes for non-PE and 10 bytes for PE.

## Control Flow
The header sets line-number size based on `COFF_WITH_PE`, includes generic COFF with COMDAT aux support, validates SH magic, and selects relocation layout by PE/non-PE configuration. Backend relocation code interprets the SH relocation type constants.

## Dependencies
It includes `coff/external.h` and depends on `COFF_WITH_PE` to choose line-number and relocation layouts. PE defaults align with the shared PE/COFF model.

## Integration Points
SH BFD, assembler, and linker support uses this header for big-endian, little-endian, and Windows CE SH targets. PE/COFF integration covers WinCE object files and images.

## Risks
Line-number size changes with PE configuration, as does relocation size. The comment about H8 in the relocation section is inherited wording and should not override SH-specific structure definitions. Not all relocation constants are actually used, so tests should distinguish accepted from generated forms.

## Test/Build Signals
Tests should recognize all SH magic values, compile both `COFF_WITH_PE` and non-PE configurations, verify `RELSZ` 10 vs 16, and exercise common SH PC-relative, immediate, and WinCE relocations.
