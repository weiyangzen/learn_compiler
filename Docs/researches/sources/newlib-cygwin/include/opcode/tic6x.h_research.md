# Research: sources/newlib-cygwin/include/opcode/tic6x.h

## Purpose

`tic6x.h` defines the public opcode metadata model for TI C6x support. It describes instruction fields, formats, operands, coding methods, pipeline classes, control registers, opcode entries, opcode IDs, and fetch packet header metadata used by assembler and disassembler code.

## Important APIs and Data Structures

- `tic6x_insn_field_id`, `tic6x_bitfield`, `tic6x_insn_field`, and `tic6x_insn_format` describe how fields are laid out in an instruction format.
- `tic6x_insn_format_id` is generated from `tic6x-insn-formats.h`, and `tic6x_insn_format_table` exposes the format descriptors.
- `tic6x_field_from_fmt(...)` looks up a field descriptor inside a format.
- ISA masks such as `TIC6X_INSN_C62X`, `TIC6X_INSN_C64X`, `TIC6X_INSN_C64XP`, and related masks gate instruction availability.
- Opcode flags such as `TIC6X_FLAG_LOAD`, `TIC6X_FLAG_STORE`, `TIC6X_FLAG_NO_CROSS`, `TIC6X_FLAG_CALL`, compact-instruction flags, and `TIC6X_FLAG_PREFER(n)` provide matching, scheduling, and decoding annotations.
- `tic6x_operand_form`, `tic6x_rw`, and `tic6x_operand_info` model source syntax, operand size, read/write role, and operand timing.
- `tic6x_coding_method` and `tic6x_coding_field` describe how operands become instruction field values.
- `tic6x_pipeline_type` groups instructions by latency and resource behavior.
- `tic6x_ctrl`, `tic6x_ctrl_id`, and `tic6x_ctrl_table` describe control registers from `tic6x-control-registers.h`.
- `tic6x_opcode`, `tic6x_opcode_id`, and `tic6x_opcode_table` define the instruction table generated from `tic6x-opcode-table.h`.
- `tic6x_fetch_packet_header` stores decoded fetch-packet header state for compact words, protection, register set, data size, branch/saturation bits, and parallel bits.

## Control Flow

Consumers first select or decode an instruction format, then use field descriptors to extract or insert field values. Opcode lookup compares fixed fields and ISA masks, maps operands through `tic6x_operand_info`, and applies `tic6x_coding_field` rules to produce or read variable fields. Fetch-packet handling supplies context such as compact-word selection and packet parallel bits, which modifies how compact C6x instructions are interpreted.

## Dependencies

The header includes `bfd.h` for `bfd_boolean` and `symcat.h` for token concatenation. It includes `tic6x-insn-formats.h`, `tic6x-control-registers.h`, and `tic6x-opcode-table.h` through macro expansion to generate enums. The opcode table depends on matching names across field IDs, coding methods, pipeline types, operand forms, and instruction formats.

## Integration Points

Assembler code uses this schema to validate operands, choose opcode variants, encode constants/registers/memory modes, apply relocations, and enforce ISA options. Disassembler code uses it to match masks, extract fields, name registers/control registers, and report instruction packets. Pipeline and packet-oriented tools can use the read/write timing, pipeline type, and flags to reason about hazards and packet legality.

## Risks

- Table dimensions such as `TIC6X_MAX_FIXED_FIELDS`, `TIC6X_MAX_OPERANDS`, and `TIC6X_MAX_VAR_FIELDS` are hard limits shared with macro-generated entries; exceeding them causes initializer or truncation failures.
- Many enum values are generated through included data files, so include order and macro definitions are part of the ABI.
- Compact 16-bit instruction flags and pseudo field positions overlap normal flag storage and require careful bit allocation.
- Operand timing comments document special cases not fully represented by `tic6x_operand_info`; relying only on the struct may miss hazards.
- ISA mask semantics are additive across processor supersets, so incorrect masks can enable or disable instructions for whole target families.

## Test and Build Signals

Compilation should validate that generated enum values and table sizes match all included data. Good tests include C6x assembler/disassembler round trips across ISA variants, compact instruction decoding with fetch-packet headers, control-register access, PC-relative and DP-relative relocations, load/store addressing modes, and ambiguous mnemonic selection using preference flags. Warnings about missing initializers, enum redefinitions, or array bounds indicate broken integration.
