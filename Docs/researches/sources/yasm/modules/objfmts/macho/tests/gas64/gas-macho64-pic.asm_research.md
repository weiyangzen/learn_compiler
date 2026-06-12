# Research: sources/yasm/modules/objfmts/macho/tests/gas64/gas-macho64-pic.asm

## Purpose
This assembly fixture exercises Mach-O object-format handling for `gas-macho64-pic.asm`. It is intentionally small and declarative, using assembler directives and relocation expressions to force specific symbol, section, or relocation records in generated objects.

## Important APIs/Data Structures
Important source-level constructs include sections no explicit section directives; exported symbols no exported symbols; external/common declarations none; labels labels are implicit or absent. Relocation-sensitive operands include `movq _foo@GOTPCREL(%rip), %rax`, `pushq _foo@GOTPCREL(%rip)`, `movl _foo(%rip), %eax`, `movl _foo+4(%rip), %eax`, `movb  $0x12, _foo(%rip)`, `movl  $0x12345678, _foo(%rip)`.

## Control Flow
Assembly is linear: directives establish mode and sections, labels bind offsets, data/instruction directives create bytecode, and object-format-specific annotations are resolved during assembly into symbol table entries, relocations, and section metadata.

## Dependencies
Depends on the Yasm assembler, the selected Mach-O object-format backend, and the parser syntax implied by the containing test directory (NASM by default, GAS where `-p gas` harnesses are used). Expected `.hex` files named beside the fixture provide byte-level comparison data when listed in Makefile fragments.

## Integration Points
Integrated through nearby test scripts and Makefile fragments under `sources/yasm/modules/objfmts/macho/tests/gas64`. The fixture output is normally produced by `out_test.sh` with the object-format flags declared by that directory.

## Risks
Changes to expression simplification, symbol visibility/type parsing, section attribute handling, or relocation selection can change this fixture output even when instruction bytes look unchanged.

## Test/Build Signals
The primary signal is successful assembly and stable object bytes/relocation records against the companion expected output in the test suite; negative fixtures signal success by producing the expected diagnostic.
