# Research: sources/yasm/modules/objfmts/win64/tests/win64-dataref.asm

## Purpose
This assembly fixture exercises Win64 COFF object-format handling for `win64-dataref.asm`. It is intentionally small and declarative, using assembler directives and relocation expressions to force specific symbol, section, or relocation records in generated objects.

## Important APIs/Data Structures
Important source-level constructs include sections `[SECTION .data]`, `[SECTION .bss]`, `[SECTION .text]`, `[SECTION .pdata]`, `[SECTION .xdata]`, `[SECTION _FOO]`; exported symbols `global		x86ident`, `global		__savident`; external/common declarations `extern		foobar		; :proc`, `extern		foobar2		; :abs`, `extern		foobar3		; :qword`, `extern		foobar4		; :byte`; labels `x86ident`, `ret`, `trap:		sub	rsp, 256`, `int3`, `$$xdatasym`. Relocation-sensitive operands include `lea	rdx, [foobar wrt rip]`, `movzx	rax, byte [foobar wrt rip]`, `lea	rdx, [trap wrt rip]`, `movzx	rax, byte [trap wrt rip]`, `mov	ebx, [foobar3 wrt rip]`, `lea	rdx, [foobar3 wrt rip]`, `mov	rax, [foobar3 wrt rip]`, `mov	rbx, [foobar3 wrt rip]`, and 4 more.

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
