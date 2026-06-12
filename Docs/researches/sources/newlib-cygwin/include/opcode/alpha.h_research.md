# Research: sources/newlib-cygwin/include/opcode/alpha.h

## Purpose

`alpha.h` defines the Alpha opcode and operand table interface shared by GAS, GDB, and GNU binutils. It describes how instruction words are matched, how operands are inserted and extracted, and which processor extensions make each opcode available.

## Important APIs and Data Structures

- `struct alpha_opcode` contains the mnemonic, opcode value, opcode mask, availability flags, and up to four operand table indexes.
- `alpha_opcodes` and `alpha_num_opcodes` expose the sorted opcode table.
- CPU availability flags include `AXP_OPCODE_BASE`, `AXP_OPCODE_EV4`, `AXP_OPCODE_EV5`, `AXP_OPCODE_EV6`, `AXP_OPCODE_BWX`, `AXP_OPCODE_CIX`, `AXP_OPCODE_MAX`, and `AXP_OPCODE_NOPAL`.
- `AXP_OP(i)` extracts the six-bit major opcode and `AXP_NOPS` defines the number of major opcode slots.
- `struct alpha_operand` describes bit width, shift, default relocation, syntax flags, and optional insert/extract callbacks.
- Operand flags include fake operands, parenthesized/comma syntax, integer and floating register markers, relative displacement, signed/unsigned interpretation, overflow suppression, and optional operand defaults.
- Register number macros define the common Alpha ABI names such as `AXP_REG_V0`, `AXP_REG_A0`, `AXP_REG_RA`, `AXP_REG_GP`, `AXP_REG_SP`, and `AXP_REG_ZERO`.

## Control Flow

During assembly, a mnemonic selects one or more `alpha_opcode` entries. Each operand index references `alpha_operands`; ordinary operands are masked and shifted into the instruction word, while special operands use an `insert` callback that may also report warnings. Optional operands can default to zero, the first operand, or the second operand.

During disassembly, the instruction word is matched with `(instruction & mask) == opcode` in table order. Operands are extracted with the default mask/shift/sign-extension rules or by an `extract` callback. Relative operands are eligible for symbolic printing by the disassembler.

## Dependencies

This header is self-contained for type declarations and constants. It depends on external opcode and operand table definitions and on relocation enum values stored in `default_reloc`, but it does not include BFD headers itself.

## Integration Points

The opcode table order is part of the disassembler behavior: it is sorted by major opcode and otherwise arranged in preference order. GAS uses the insert callbacks and operand flags to parse and encode assembly, while GDB/binutils disassemblers use masks, extraction callbacks, relative markers, and register constants to render instructions.

## Risks

The operand callback contract assumes two's-complement arithmetic and permits warning-producing insertions, so callers must not treat every warning as a hard failure. A flags value of zero also acts as an end-of-arguments marker for operand typing, which is why unsigned operands have an explicit flag. Changing table order can change disassembly output for ambiguous encodings.

## Test and Build Signals

Signals include successful assembly/disassembly builds using `alpha_opcodes` and `alpha_operands`, correct major opcode bucketing through `AXP_OP`, proper feature filtering for EV and extension instructions, expected optional operand defaults, correct sign extension for signed operands, and stable symbolic printing for relative branches.
