# Research: sources/yasm/modules/objfmts/macho/tests/gas32/gas-macho32.asm

## Purpose
This assembly fixture exercises Mach-O object-format handling for `gas-macho32.asm`. It is intentionally small and declarative, using assembler directives and relocation expressions to force specific symbol, section, or relocation records in generated objects.

## Important APIs/Data Structures
Important source-level constructs include sections `.text`, `.data`; exported symbols `.globl _lrotate	# [1]`, `.globl _greet		# [1]`, `.globl _asmstr		# [2]`, `.globl _textptr	# [2]`, `.globl _selfptr	# [2]`, `.globl _integer	# [3]`; external/common declarations `.comm _commvar, 4	# [7]`; labels `_lrotate:			# [1]`, `Llabel:	  roll %eax		# [4] [8]`, `ret`, `_greet`, `_asmstr: .asciz "hello, world"	# [2]`, `_printfstr: .asciz "integer==%d, localint==%d, commvar=%d\n"`, `localptr:  .long localint	# [5] [17]`, `_textptr:  .long _greet		# [15]`, and 1 more. Relocation-sensitive operands include no explicit special relocation operands.

## Control Flow
Assembly is linear: directives establish mode and sections, labels bind offsets, data/instruction directives create bytecode, and object-format-specific annotations are resolved during assembly into symbol table entries, relocations, and section metadata.

## Dependencies
Depends on the Yasm assembler, the selected Mach-O object-format backend, and the parser syntax implied by the containing test directory (NASM by default, GAS where `-p gas` harnesses are used). Expected `.hex` files named beside the fixture provide byte-level comparison data when listed in Makefile fragments.

## Integration Points
Integrated through nearby test scripts and Makefile fragments under `sources/yasm/modules/objfmts/macho/tests/gas32`. The fixture output is normally produced by `out_test.sh` with the object-format flags declared by that directory.

## Risks
Changes to expression simplification, symbol visibility/type parsing, section attribute handling, or relocation selection can change this fixture output even when instruction bytes look unchanged.

## Test/Build Signals
The primary signal is successful assembly and stable object bytes/relocation records against the companion expected output in the test suite; negative fixtures signal success by producing the expected diagnostic.
