# Research: sources/newlib-cygwin/include/coff/powerpc.h

## Purpose
`coff/powerpc.h` defines basic PowerPC COFF/PE details, drawing from RS/6000 and i386 conventions. It supplies file flags, PowerPC NT magic, PE signatures, optional-header magic, and relocation record layout.

## Important APIs/Data Structures
Important macros include `F_RELFLG`, `F_EXEC`, `F_LNNO`, `F_LSYMS`, `PPCMAGIC`, `DOSMAGIC`, `NT_SIGNATURE`, `IMAGE_NT_OPTIONAL_HDR_MAGIC`, `PPCBADMAG`, `RELOC`, and `RELSZ`. The only local structure is the standard 10-byte `external_reloc`.

## Control Flow
The header configures generic COFF with 2-byte line numbers and COMDAT aux fields, then target readers validate `PPCMAGIC` and parse standard COFF relocation records. PE-aware code uses the DOS/NT signature constants and optional-header magic.

## Dependencies
It includes `coff/external.h` and shares PE constants with other target headers.

## Integration Points
PowerPC Windows NT COFF/PE support uses this header for object recognition, section/symbol record layout through generic COFF, and relocation table parsing.

## Risks
The `PPCMAGIC` value is described as observed from a Windows NT box, so cross-tool compatibility should be verified against real objects. This basic header does not define PowerPC relocation type meanings; backend code must supply them.

## Test/Build Signals
Tests should recognize `PPCMAGIC`, parse 10-byte relocations, verify COMDAT aux support, and inspect PE signatures and optional-header magic in PowerPC COFF/PE fixtures.
