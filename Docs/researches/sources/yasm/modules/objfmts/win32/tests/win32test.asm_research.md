# Research: sources/yasm/modules/objfmts/win32/tests/win32test.asm

## Purpose
This assembly fixture exercises Win32 COFF object-format handling for `win32test.asm`. It is intentionally small and declarative, using assembler directives and relocation expressions to force specific symbol, section, or relocation records in generated objects.

## Important APIs/Data Structures
Important source-level constructs include sections `[SECTION .text]`, `[SECTION .data]`, `[SECTION .bss]`; exported symbols `[GLOBAL _lrotate]	; [1]`, `[GLOBAL _greet]		; [1]`, `[GLOBAL _asmstr]	; [2]`, `[GLOBAL _textptr]	; [2]`, `[GLOBAL _selfptr]	; [2]`, `[GLOBAL _integer]	; [3]`; external/common declarations `[EXTERN _printf]	; [10]`, `[COMMON _commvar 4]	; [7]`; labels `_lrotate:			; [1]`, `ret`. Relocation-sensitive operands include no explicit special relocation operands.

## Control Flow
Assembly is linear: directives establish mode and sections, labels bind offsets, data/instruction directives create bytecode, and object-format-specific annotations are resolved during assembly into symbol table entries, relocations, and section metadata.

## Dependencies
Depends on the Yasm assembler, the selected Win32 COFF object-format backend, and the parser syntax implied by the containing test directory (NASM by default, GAS where `-p gas` harnesses are used). Expected `.hex` files named beside the fixture provide byte-level comparison data when listed in Makefile fragments.

## Integration Points
Integrated through nearby test scripts and Makefile fragments under `sources/yasm/modules/objfmts/win32/tests`. The fixture output is normally produced by `out_test.sh` with the object-format flags declared by that directory.

## Risks
Changes to expression simplification, symbol visibility/type parsing, section attribute handling, or relocation selection can change this fixture output even when instruction bytes look unchanged.

## Test/Build Signals
The primary signal is successful assembly and stable object bytes/relocation records against the companion expected output in the test suite; negative fixtures signal success by producing the expected diagnostic.
