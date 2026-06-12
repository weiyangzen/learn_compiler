# Research: sources/yasm/modules/objfmts/macho/tests/nasm32/macho32-sect.asm

## Purpose
This assembly fixture targets Mach-O section handling. It stresses section naming, alignment, attributes, absolute/virtual placement, or section-size edge cases consumed by the object writer.

## Important APIs/Data Structures
Important source-level constructs include sections `section .data`, `section __x`, `section __y segname=__Y`, `section __Z, __z`, `section __Y __bar`, `section __reallylongname12345`, `section __REALLYLONGSEGNAME __1`, `section __2 __reallylongsectname`, and 1 more; exported symbols no exported symbols; external/common declarations none; labels labels are implicit or absent. Relocation-sensitive operands include no explicit special relocation operands.

## Control Flow
Assembly is linear: directives establish mode and sections, labels bind offsets, data/instruction directives create bytecode, and object-format-specific annotations are resolved during assembly into symbol table entries, relocations, and section metadata.

## Dependencies
Depends on the Yasm assembler, the selected Mach-O object-format backend, and the parser syntax implied by the containing test directory (NASM by default, GAS where `-p gas` harnesses are used). Expected `.hex` files named beside the fixture provide byte-level comparison data when listed in Makefile fragments.

## Integration Points
Integrated through nearby test scripts and Makefile fragments under `sources/yasm/modules/objfmts/macho/tests/nasm32`. The fixture output is normally produced by `out_test.sh` with the object-format flags declared by that directory.

## Risks
Changes to expression simplification, symbol visibility/type parsing, section attribute handling, or relocation selection can change this fixture output even when instruction bytes look unchanged.

## Test/Build Signals
The primary signal is successful assembly and stable object bytes/relocation records against the companion expected output in the test suite; negative fixtures signal success by producing the expected diagnostic.
