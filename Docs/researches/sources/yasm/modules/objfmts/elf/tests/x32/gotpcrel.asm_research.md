# Research: sources/yasm/modules/objfmts/elf/tests/x32/gotpcrel.asm

## Purpose
This assembly fixture targets ELF relocation encoding. It combines labels, current-position expressions, external symbols, GOT/PLT/TLS or RIP-relative forms, and section crossings to validate object writer fixups.

## Important APIs/Data Structures
Important source-level constructs include sections no explicit section directives; exported symbols no exported symbols; external/common declarations none; labels `var`. Relocation-sensitive operands include `mov rax, [var wrt ..got]`, `mov rax, [var wrt ..gotpcrel]		; should be error/warning?`, `mov rax, [rel var wrt ..got]		; automatic promotion to GOTPCREL`, `mov rax, [rel var wrt ..gotpcrel]`.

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
