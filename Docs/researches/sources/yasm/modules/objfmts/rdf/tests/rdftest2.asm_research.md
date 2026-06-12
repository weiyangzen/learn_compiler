# Research: sources/yasm/modules/objfmts/rdf/tests/rdftest2.asm

## Purpose
This assembly fixture exercises RDF/RDOFF object-format handling for `rdftest2.asm`. It is intentionally small and declarative, using assembler directives and relocation expressions to force specific symbol, section, or relocation records in generated objects.

## Important APIs/Data Structures
Important source-level constructs include sections `[SECTION .text]`, `[SECTION .data]`, `[SECTION .bss]`; exported symbols `[GLOBAL _farproc]`, `[GLOBAL _fardata]`; external/common declarations `[EXTERN _test1proc]`, `[EXTERN localdata2]`, `[EXTERN _term]`; labels `_farproc`, `ret`, `myproc`, `_fardata:	dw _term	; [4]`, `_localref:	dd _farproc	; [2]`, `mybssdata:	resw 1`. Relocation-sensitive operands include no explicit special relocation operands.

## Control Flow
Assembly is linear: directives establish mode and sections, labels bind offsets, data/instruction directives create bytecode, and object-format-specific annotations are resolved during assembly into symbol table entries, relocations, and section metadata.

## Dependencies
Depends on the Yasm assembler, the selected RDF/RDOFF object-format backend, and the parser syntax implied by the containing test directory (NASM by default, GAS where `-p gas` harnesses are used). Expected `.hex` files named beside the fixture provide byte-level comparison data when listed in Makefile fragments.

## Integration Points
Integrated through nearby test scripts and Makefile fragments under `sources/yasm/modules/objfmts/rdf/tests`. The fixture output is normally produced by `out_test.sh` with the object-format flags declared by that directory.

## Risks
Changes to expression simplification, symbol visibility/type parsing, section attribute handling, or relocation selection can change this fixture output even when instruction bytes look unchanged.

## Test/Build Signals
The primary signal is successful assembly and stable object bytes/relocation records against the companion expected output in the test suite; negative fixtures signal success by producing the expected diagnostic.
