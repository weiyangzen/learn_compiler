# Research: sources/yasm/modules/objfmts/win64/tests/win64-dataref2.asm

## Purpose
This assembly fixture exercises Win64 COFF object-format handling for `win64-dataref2.asm`. It is intentionally small and declarative, using assembler directives and relocation expressions to force specific symbol, section, or relocation records in generated objects.

## Important APIs/Data Structures
Important source-level constructs include sections `section .text`, `section .data`; exported symbols no exported symbols; external/common declarations none; labels `bar`, `foo`. Relocation-sensitive operands include `mov eax, [foo wrt rip]`, `shl dword [foo wrt rip], 5`, `cmp dword [foo wrt rip], 16`, `cmp word [foo wrt rip], 10000`, `cmp dword [foo wrt rip], 10000000`.

## Control Flow
Assembly is linear: directives establish mode and sections, labels bind offsets, data/instruction directives create bytecode, and object-format-specific annotations are resolved during assembly into symbol table entries, relocations, and section metadata.

## Dependencies
Depends on the Yasm assembler, the selected Win64 COFF object-format backend, and the parser syntax implied by the containing test directory (NASM by default, GAS where `-p gas` harnesses are used). Expected `.hex` files named beside the fixture provide byte-level comparison data when listed in Makefile fragments.

## Integration Points
Integrated through nearby test scripts and Makefile fragments under `sources/yasm/modules/objfmts/win64/tests`. The fixture output is normally produced by `out_test.sh` with the object-format flags declared by that directory.

## Risks
Changes to expression simplification, symbol visibility/type parsing, section attribute handling, or relocation selection can change this fixture output even when instruction bytes look unchanged.

## Test/Build Signals
The primary signal is successful assembly and stable object bytes/relocation records against the companion expected output in the test suite; negative fixtures signal success by producing the expected diagnostic.
