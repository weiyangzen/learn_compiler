# Research: sources/yasm/modules/objfmts/elf/tests/gasx32/elf_gasx32_reloc.asm

## Purpose
This assembly fixture targets ELF relocation encoding. It combines labels, current-position expressions, external symbols, GOT/PLT/TLS or RIP-relative forms, and section crossings to validate object writer fixups.

## Important APIs/Data Structures
Important source-level constructs include sections `.data`, `.text`; exported symbols `.globl _VAR`, `.globl _VAR3`; external/common declarations `.comm _ZEROVAR, 32, 16`, `.comm _VAR, 16, 16`; labels `_ZEROVAR`, `_VAR`, `_VAR2`, `_VAR3`. Relocation-sensitive operands include `movq %rax, _VAR(%rip)`, `movq _VAR+8(%rip), %rcx`, `movlpd _VAR(%rip), %xmm1`, `movq %rax, _VAR2(%rip)`, `movq _VAR2+8(%rip), %rcx`, `movlpd _VAR2(%rip), %xmm1`, `movq %rax, _VAR3(%rip)`, `movq _VAR3+8(%rip), %rcx`, and 1 more.

## Control Flow
Assembly is linear: directives establish mode and sections, labels bind offsets, data/instruction directives create bytecode, and object-format-specific annotations are resolved during assembly into symbol table entries, relocations, and section metadata.

## Dependencies
Depends on the Yasm assembler, the selected ELF object-format backend, and the parser syntax implied by the containing test directory (NASM by default, GAS where `-p gas` harnesses are used). Expected `.hex` files named beside the fixture provide byte-level comparison data when listed in Makefile fragments.

## Integration Points
Integrated through nearby test scripts and Makefile fragments under `sources/yasm/modules/objfmts/elf/tests/gasx32`. The fixture output is normally produced by `out_test.sh` with the object-format flags declared by that directory.

## Risks
Changes to expression simplification, symbol visibility/type parsing, section attribute handling, or relocation selection can change this fixture output even when instruction bytes look unchanged.

## Test/Build Signals
The primary signal is successful assembly and stable object bytes/relocation records against the companion expected output in the test suite; negative fixtures signal success by producing the expected diagnostic.
