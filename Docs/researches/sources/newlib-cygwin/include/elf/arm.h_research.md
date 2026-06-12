# Research: sources/newlib-cygwin/include/elf/arm.h

## Purpose
`elf/arm.h` defines ARM ELF ABI flags, ARM-specific section/program/symbol constants, CPU attribute values, relocation numbers, mapping-symbol constants, unwind section names, and symbol branch-type helpers.

## Important APIs/Data Structures
Important macros include `EF_ARM_*`, `EF_ARM_EABI_VERSION`, EABI version constants, `PT_ARM_EXIDX`, `SHT_ARM_EXIDX`, `SHT_ARM_ATTRIBUTES`, `SHF_ENTRYSECT`, `SHF_COMDEF`, `PF_ARM_*`, `TAG_CPU_ARCH_*`, `STT_ARM_TFUNC`, and unwind section string macros. `elf_arm_reloc_type` covers classic ARM, Thumb, MOVW/MOVT, TLS, GOT/PLT, ALU/LDR/SBREL, and private relocation values. `enum arm_st_branch_type` and `ARM_SYM_BRANCH_TYPE` encode branch-type metadata in `st_target_internal`.

## Control Flow
There is no function body. Build-time relocation macros generate enums; linker, assembler, and disassembler code use the constants to interpret `e_flags`, section types, mapping symbols, and relocation records.

## Dependencies
It includes `elf/reloc-macros.h` and depends on common ELF ranges such as `PT_LOPROC`, `SHT_LOPROC`, `STT_LOPROC`, and `STT_HIPROC`.

## Integration Points
The header integrates ARM/Thumb code generation, EABI compatibility checks, `.ARM.exidx` unwind handling, attributes parsing, TLS relocations, and branch-stub/linker relaxation logic.

## Risks
Several old ABI flags conflict numerically with EABI semantics; code must interpret them in ABI context. ARM and Thumb relocations with similar names are not interchangeable, and branch-type bits are stored in a BFD-internal symbol field.

## Test/Build Signals
Useful signals include ARM ELF target builds, EABI flag compatibility tests, `.ARM.exidx` unwind fixture links, ARM/Thumb relocation coverage, attribute-section parsing, and branch-stub tests.
