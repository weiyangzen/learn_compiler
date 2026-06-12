# Research: sources/yasm/modules/objfmts/xdf/tests/xdflong.asm

## Purpose
This assembly fixture exercises XDF object-format handling for `xdflong.asm`. It is intentionally small and declarative, using assembler directives and relocation expressions to force specific symbol, section, or relocation records in generated objects.

## Important APIs/Data Structures
Important source-level constructs include sections `SECTION CODE ABSOLUTE=0xFFFFFFFF00000000 FLAT USE64`, `SECTION SETUP ALIGN=16 FLAT USE16`, `SECTION IDTP ALIGN=16 FLAT USE64`, `SECTION IDTR ABSOLUTE=0x00000000 FLAT USE16`, `SECTION PAGE ALIGN=4096 FLAT`, `SECTION SMM ABSOLUTE=0x00038000 USE16`, `SECTION RESET ABSOLUTE=0xFFFFFFF0 USE16`; exported symbols no exported symbols; external/common declarations none; labels `test_code`, `hlt`, `setup`, `wrmsr`, `long_mode`, `gdt0:	dq 0				; 0x0000 - Null descriptor`, `gdt_`, `idt0:	idesc64 isrL, 0x0008, 0		; 0x00,  0   #DE, Divide Error`, and 4 more. Relocation-sensitive operands include `%macro descriptor 5`, `descriptor 0xB, %1, %2, 0x9 | (%3 & 0x3) << 1, 0xD`, `gdt0:	dq 0				; 0x0000 - Null descriptor`.

## Control Flow
Assembly is linear: directives establish mode and sections, labels bind offsets, data/instruction directives create bytecode, and object-format-specific annotations are resolved during assembly into symbol table entries, relocations, and section metadata.

## Dependencies
Depends on the Yasm assembler, the selected XDF object-format backend, and the parser syntax implied by the containing test directory (NASM by default, GAS where `-p gas` harnesses are used). Expected `.hex` files named beside the fixture provide byte-level comparison data when listed in Makefile fragments.

## Integration Points
Integrated through nearby test scripts and Makefile fragments under `sources/yasm/modules/objfmts/xdf/tests`. The fixture output is normally produced by `out_test.sh` with the object-format flags declared by that directory.

## Risks
Changes to expression simplification, symbol visibility/type parsing, section attribute handling, or relocation selection can change this fixture output even when instruction bytes look unchanged.

## Test/Build Signals
The primary signal is successful assembly and stable object bytes/relocation records against the companion expected output in the test suite; negative fixtures signal success by producing the expected diagnostic.
