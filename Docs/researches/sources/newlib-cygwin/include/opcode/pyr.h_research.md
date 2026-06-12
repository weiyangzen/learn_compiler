# Research: sources/newlib-cygwin/include/opcode/pyr.h

## Purpose
`pyr.h` embeds an early Pyramid architecture opcode table for GDB-style disassembly/assembly support. It defines operand-mode masks, instruction word layout, and direct opcode rows.

## Important APIs/Data Structures
`struct pyr_datum` contains operand count, argument string, valid operand-mode mask, and opcode byte/code. `pyr_insn_format` is a bitfield view of an instruction word with mode, operator, index scale, index register, and two operand fields. `struct pyr_opcode` maps a mnemonic to a `pyr_datum`.

Common masks include `GEN_TO_REG`, `UNKNOWN`, `ANY`, `CONVERT`, `K_TO_REG`, `I_TO_REG`, and exclusions like `NOTK_TO_REG`. Convenience macros alias fields (`pyr_how`, `pyr_nargs`, `pyr_mask`, `pyr_name`). The header directly defines `pyr_opcodes[]` and leaves many speculative rows disabled under `#if 0`.

## Control Flow
Consumers select rows by mnemonic/opcode, use `pyr_mask` to determine valid addressing-mode combinations, and use the instruction-format fields to decode operand locations, indexing, and immediate/offset word counts. Some instructions have deliberate multiple rows for alternate operand counts, such as `call`, `ret`, and `rcsp`.

## Dependencies
The inspected header has no guard and defines table data directly. It relies on consumers preserving table ordering for grouped mnemonics and on old Pyramid-specific parser assumptions.

## Integration Points
It integrates Pyramid opcode lookup, operand-mode validation, disassembly of indexed/indirect addressing, and handling of irregular call/return forms.

## Risks
The file itself documents uncertainty about many instructions and disabled rows. Direct table definitions can cause duplicate symbols. Bitfield layout in `pyr_insn_format` is compiler- and endian-sensitive if used over raw instruction words. `UNKNOWN` allows broad operand matches.

## Test/Build Signals
Signals include Pyramid target build success, table inclusion/linkage checks, operand-mode validation tests, disassembly tests for indexed/offset forms, and special-case tests for call/ret alternate operand counts.
