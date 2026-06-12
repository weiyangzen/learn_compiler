# Research: sources/yasm/modules/objfmts/elf/tests/amd64/elfso64.asm

## Purpose
This AMD64 assembly fixture stresses ELF64 shared-object-style relocation forms. Its comments state the code is not an example of working shared-library code; it exists to test AMD64 ELF WRT relocations.

## Important APIs/Data Structures
The file uses `[BITS 64]`, `[GLOBAL ...:function]`, `[GLOBAL ...:data size]`, `[EXTERN]`, `[COMMON]`, and section directives for `.text`, `.data`, and `.bss`. It references `_GLOBAL_OFFSET_TABLE_`, `..gotpcrel`, `..got`, `..sym`, and `..plt` WRT forms.

## Control Flow
The fixture defines two exported text symbols, `lrotate` and `greet`. `lrotate` uses a local label and loop. `greet` loads values through GOT/GOTPCREL forms, calls `printf wrt ..plt`, and references data, BSS, common, and local symbols. Data and BSS sections define exported and local objects.

## Dependencies
The test depends on AMD64 instruction encoding, ELF symbol type/size qualifiers, common-symbol handling, local-label handling, GOT/PLT special symbols, and RELA relocation addends.

## Integration Points
It targets `elf-objfmt.c` symbol-table construction and `elf-x86-amd64.c` WRT relocation mapping. It is registered by the AMD64 test makefile and run by the AMD64 test script.

## Risks
This fixture mixes many relocation classes and symbol visibilities in one file. A regression in local symbol rewriting, `STT_TLS`-adjacent WRT handling, common symbols, or RELA addends could change expected bytes. The source also intentionally contains old calling-sequence style code that should not be interpreted as ABI guidance.

## Test/Build Signals
The expected output is `elfso64.hex`. A passing AMD64 ELF test run confirms the combined GOT, PLT, section, common, and symbol-table behavior remains stable.
