# Research: sources/yasm/modules/objfmts/win32/tests/gas/win32secrel32.asm

## Purpose
This assembly fixture exercises Win32 COFF object-format handling for `win32secrel32.asm`. It is intentionally small and declarative, using assembler directives and relocation expressions to force specific symbol, section, or relocation records in generated objects.

## Important APIs/Data Structures
Important source-level constructs include sections `.text`, `.data`, `.section .rdata`; exported symbols no exported symbols; external/common declarations none; labels `pre04:	.ascii "<<<<"`, `pre0d:	.ascii "<<<"`, `pre16:	.ascii "<<"`, `pre1f:	.ascii "<"`, `sam04:	.ascii "<<<<"`, `sam0d:	.ascii "<<<"`, `sam16:	.ascii "<<"`, `sam1f:	.ascii "<"`, and 4 more. Relocation-sensitive operands include `.secrel32 pre04`, `.secrel32 pre0d`, `.secrel32 pre16`, `.secrel32 pre1f`, `.secrel32 sam04`, `.secrel32 sam0d`, `.secrel32 sam16`, `.secrel32 sam1f`, and 4 more.

## Control Flow
Assembly is linear: directives establish mode and sections, labels bind offsets, data/instruction directives create bytecode, and object-format-specific annotations are resolved during assembly into symbol table entries, relocations, and section metadata.

## Dependencies
Depends on the Yasm assembler, the selected Win32 COFF object-format backend, and the parser syntax implied by the containing test directory (NASM by default, GAS where `-p gas` harnesses are used). Expected `.hex` files named beside the fixture provide byte-level comparison data when listed in Makefile fragments.

## Integration Points
Integrated through nearby test scripts and Makefile fragments under `sources/yasm/modules/objfmts/win32/tests/gas`. The fixture output is normally produced by `out_test.sh` with the object-format flags declared by that directory.

## Risks
Changes to expression simplification, symbol visibility/type parsing, section attribute handling, or relocation selection can change this fixture output even when instruction bytes look unchanged.

## Test/Build Signals
The primary signal is successful assembly and stable object bytes/relocation records against the companion expected output in the test suite; negative fixtures signal success by producing the expected diagnostic.
