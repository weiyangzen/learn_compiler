# Research: sources/yasm/modules/arch/lc3b/lc3barch.h

## Purpose
Private LC-3b architecture header shared by architecture and bytecode implementation files.

## Important APIs/Data Structures
Defines `lc3b_imm_type` enum, `lc3b_insn` with `yasm_value imm`, `lc3b_imm_type imm_type`, and `opcode`, plus prototypes for instruction transform, parser checks, int output, empty instruction creation, and EA destruction.

## Control Flow
The header classifies immediates by bit width and PC/word/byte scaling, allowing parsed instructions to carry one generic `yasm_value` plus an encoding type into bytecode output.

## Dependencies
Depends on libyasm core types included before or through translation units, especially `yasm_value`, `yasm_bytecode`, `yasm_arch`, `yasm_intnum`, and `yasm_effaddr`.

## Integration Points
Integrates generated/parser LC-3b instruction code with architecture callbacks and bytecode emission.

## Risks
Risks include enum/output switch drift: adding an immediate type requires updates in printing, span handling, and byte emission.

## Test/Build Signals
Build signal is successful inclusion by `lc3barch.c`, `lc3bbc.c`, and generated LC-3b parser code.
