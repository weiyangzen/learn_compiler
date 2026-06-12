# Research: sources/newlib-cygwin/include/opcode/score-inst.h

## Purpose
`score-inst.h` defines S+core instruction classification, operand/immediate data types, load/store opcode helpers, operand shift encodings, instruction classes, and architecture globals shared by assembler and ELF backend code.

## Important APIs/Data Structures
Macros identify unaligned load/store encodings, 16-bit load/store subopcodes, pseudo-load/store masks, and special constants such as `REG_TMP`. Small enums classify load/store operation numbers, 16-bit subopcodes, and pre/post/no-update modes.

`enum score_insn_type` is the primary operand-shape taxonomy, covering register/immediate forms, base-register lvalue/rvalue memory forms, signed immediates, PC-relative displacements, three-register forms, no-operand forms, GP/PIC/internal/synthetic classes, and special PCE/SYN forms. `enum score_data_type` classifies immediate/displacement relocation and range types such as `_IMM4`, `_SIMM16`, `_DISP24div2`, `_VALUE_HI16`, GP/PIC variants, and multi-load immediates. Operand shift macros encode register/immediate type tags plus bit positions. `enum insn_class` distinguishes 16-, 32-, 48-bit, PCE, and synthetic classes. Extern globals `score3` and `score7` select architecture mode.

## Control Flow
Assembler code classifies a parsed instruction by `score_insn_type`, validates immediate ranges through `score_data_type`, uses shift macros to insert register/immediate fields, and picks instruction class/length. Backend code can consult `score3`/`score7` to apply architecture-specific behavior.

## Dependencies
The header is guarded by `SCORE_INST_H` and otherwise self-contained. It depends on external definitions of `score3` and `score7`.

## Integration Points
It integrates S+core GAS operand parsing, immediate range checking, load/store pseudo-instruction handling, instruction length selection, relocation/PIC handling, and ELF backend architecture mode decisions.

## Risks
Enums encode table indices used elsewhere, so reordering can break range tables. Shift macros combine type tags and bit positions in one integer, requiring consistent decoding. Architecture globals create hidden state between assembler and backend.

## Test/Build Signals
Signals include S+core GAS and ELF backend builds, score3/score7 mode tests, immediate range diagnostics, 16/32/48-bit encoding tests, GP/PIC relocation tests, and pseudo load/store expansion tests.
