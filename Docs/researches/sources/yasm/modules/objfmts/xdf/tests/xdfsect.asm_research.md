# Research: sources/yasm/modules/objfmts/xdf/tests/xdfsect.asm

## Purpose
This assembly fixture targets XDF section handling. It stresses section naming, alignment, attributes, absolute/virtual placement, or section-size edge cases consumed by the object writer.

## Important APIs/Data Structures
Important source-level constructs include sections `section 1`, `section 2 use16`, `section 3 use32`, `section 4 use64`, `section 5 bss`, `section 6 flat`, `section 7 use16 flat`, `section 8 use32 bss`, and 4 more; exported symbols no exported symbols; external/common declarations none; labels labels are implicit or absent. Relocation-sensitive operands include no explicit special relocation operands.

## Control Flow
Assembly is linear: directives establish mode and sections, labels bind offsets, data/instruction directives create bytecode, and object-format-specific annotations are resolved during assembly into symbol table entries, relocations, and section metadata.

## Dependencies
Depends on the Yasm assembler, the selected XDF object-format backend, and the parser syntax implied by the containing test directory (NASM by default, GAS where `-p gas` harnesses are used). Expected `.hex` files named beside the fixture provide byte-level comparison data when listed in Makefile fragments.

## Integration Points
Integrated through nearby test scripts and Makefile fragments under `sources/yasm/modules/objfmts/xdf/tests`. The fixture output is normally produced by `out_test.sh` with the object-format flags declared by that directory.

## Risks
Changes to expression simplification, symbol visibility/type parsing, section attribute handling, or relocation selection can change this fixture output even when instruction bytes look unchanged.

## Test/Build Signals
The primary signal is successful assembly and stable object bytes/relocation records against the companion expected output in the test suite; negative fixtures signal success by producing the expected diagnostic.
