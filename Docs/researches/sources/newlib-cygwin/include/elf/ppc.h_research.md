# Research: sources/newlib-cygwin/include/elf/ppc.h

## Purpose
Defines 32-bit PowerPC ELF relocation numbers, TLS relocation classification, dynamic tags, `e_flags`, VLE flags, ordered-section type, and GNU object attribute tags.

## Important APIs/Data Structures
Exports `elf_ppc_reloc_type` with many absolute, PC-relative, branch, GOT/PLT, SDA, embedded, TLS, VLE, and GNU extension relocations. `IS_PPC_TLS_RELOC(R)` identifies TLS relocation ranges. It defines `DT_PPC_GOT`, `DT_PPC_TLSOPT`, `EF_PPC_EMB`, relocatable flags, `PF_PPC_VLE`, `SHF_PPC_VLE`, `SHT_ORDERED`, and object attribute enum values `Tag_GNU_Power_ABI_FP`, `Tag_GNU_Power_ABI_Vector`, and `Tag_GNU_Power_ABI_Struct_Return`.

## Control Flow
No runtime functions are implemented. Classification logic is encoded in the `IS_PPC_TLS_RELOC` macro.

## Dependencies
Includes `elf/reloc-macros.h` and assumes common dynamic, section, and processor-range constants.

## Integration Points
PowerPC assembler, linker, TLS optimization, VLE section/program handling, dynamic tags, readelf relocation decoding, and attribute compatibility checks all use this header.

## Risks
TLS relocation classification must stay synchronized with enum ranges. VLE flags affect instruction decoding, so losing them can make code sections disassemble or link incorrectly.

## Test/Build Signals
Signals include PowerPC target builds, TLS relocation classification tests, VLE object tests, dynamic tag parsing, attribute section parsing, and readelf relocation-name coverage.
