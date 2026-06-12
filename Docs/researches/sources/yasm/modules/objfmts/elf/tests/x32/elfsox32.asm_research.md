# Research: sources/yasm/modules/objfmts/elf/tests/x32/elfsox32.asm

## Purpose
This assembly fixture is an integration-style ELF shared-object test. It defines exported code/data/BSS symbols, locals, common storage, external calls, and position-related references to validate dynamic relocation behavior.

## Important APIs/Data Structures
Important source-level constructs include sections `[SECTION .text]`, `[SECTION .data]`, `[SECTION .bss]`; exported symbols `[GLOBAL lrotate:function] ; [1]`, `[GLOBAL greet:function]	; [1]`, `[GLOBAL asmstr:data asmstr.end-asmstr] ; [2]`, `[GLOBAL textptr:data 4]	; [2]`, `[GLOBAL selfptr:data 4]	; [2]`, `[GLOBAL integer:data 4]	; [3]`; external/common declarations `[EXTERN printf]		; [10]`, `[EXTERN _GLOBAL_OFFSET_TABLE_]`, `[COMMON commvar 4:4]	; [7]`; labels `lrotate:			; [1]`, `ret`. Relocation-sensitive operands include `mov rbx,[integer wrt ..gotpcrel wrt rip]`, `mov rbx,[_GLOBAL_OFFSET_TABLE_ wrt ..gotpcrel wrt rip]`, `mov [rbx+localint wrt ..got],eax ; [14]`, `mov rax,[rbx+commvar wrt ..got]`, `mov rax,[rbx+localptr wrt ..got] ; [13]`, `mov rax,[rbx+integer wrt ..got] ; [1] [14]`, `lea rax,[rbx+printfstr wrt ..got]`, `call printf wrt ..plt	; [11]`, and 2 more.

## Control Flow
Assembly is linear: directives establish mode and sections, labels bind offsets, data/instruction directives create bytecode, and object-format-specific annotations are resolved during assembly into symbol table entries, relocations, and section metadata.

## Dependencies
Depends on the Yasm assembler, the selected ELF object-format backend, and the parser syntax implied by the containing test directory (NASM by default, GAS where `-p gas` harnesses are used). Expected `.hex` files named beside the fixture provide byte-level comparison data when listed in Makefile fragments.

## Integration Points
Integrated through nearby test scripts and Makefile fragments under `sources/yasm/modules/objfmts/elf/tests/x32`. The fixture output is normally produced by `out_test.sh` with the object-format flags declared by that directory.

## Risks
Changes to expression simplification, symbol visibility/type parsing, section attribute handling, or relocation selection can change this fixture output even when instruction bytes look unchanged.

## Test/Build Signals
The primary signal is successful assembly and stable object bytes/relocation records against the companion expected output in the test suite; negative fixtures signal success by producing the expected diagnostic.
