# Research: sources/yasm/modules/objfmts/elf/tests/elfso.asm

## Purpose
This assembly fixture is an integration-style ELF shared-object test. It defines exported code/data/BSS symbols, locals, common storage, external calls, and position-related references to validate dynamic relocation behavior.

## Important APIs/Data Structures
Important source-level constructs include sections `SECTION .text`, `SECTION .data`, `SECTION .bss`; exported symbols `GLOBAL lrotate:function ; [1]`, `GLOBAL greet:function	; [1]`, `GLOBAL asmstr:data asmstr.end-asmstr ; [2]`, `GLOBAL textptr:data 4	; [2]`, `GLOBAL selfptr:data 4	; [2]`, `GLOBAL integer:data 4	; [3]`; external/common declarations `EXTERN printf		; [10]`, `EXTERN _GLOBAL_OFFSET_TABLE_`, `COMMON commvar 4:4	; [7]`; labels `lrotate:			; [1]`, `ret`, `.getgot:  pop ebx`. Relocation-sensitive operands include `add ebx,_GLOBAL_OFFSET_TABLE_ + $$ - .getgot wrt ..gotpc`, `mov eax,[ebx+integer wrt ..got] ; [14]`, `mov [ebx+localint wrt ..gotoff],eax ; [14]`, `mov eax,[ebx+commvar wrt ..got]`, `mov eax,[ebx+localptr wrt ..gotoff] ; [13]`, `mov eax,[ebx+integer wrt ..got] ; [1] [14]`, `lea eax,[ebx+printfstr wrt ..gotoff]`, `call printf wrt ..plt	; [11]`, and 2 more.

## Control Flow
Assembly is linear: directives establish mode and sections, labels bind offsets, data/instruction directives create bytecode, and object-format-specific annotations are resolved during assembly into symbol table entries, relocations, and section metadata.

## Dependencies
Depends on the Yasm assembler, the selected ELF object-format backend, and the parser syntax implied by the containing test directory (NASM by default, GAS where `-p gas` harnesses are used). Expected `.hex` files named beside the fixture provide byte-level comparison data when listed in Makefile fragments.

## Integration Points
Integrated through nearby test scripts and Makefile fragments under `sources/yasm/modules/objfmts/elf/tests`. The fixture output is normally produced by `out_test.sh` with the object-format flags declared by that directory.

## Risks
Changes to expression simplification, symbol visibility/type parsing, section attribute handling, or relocation selection can change this fixture output even when instruction bytes look unchanged.

## Test/Build Signals
The primary signal is successful assembly and stable object bytes/relocation records against the companion expected output in the test suite; negative fixtures signal success by producing the expected diagnostic.
