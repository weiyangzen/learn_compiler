# Research: sources/newlib-cygwin/include/opcode/aarch64.h

## Purpose

`aarch64.h` defines the shared AArch64 opcode, operand, feature, instruction, and diagnostic interface used by assembler and disassembler support. It provides the public table formats and helper predicates that connect parsed assembly, binary instruction encoding, binary decoding, and operand printing.

## Important APIs and Data Structures

- `aarch64_insn` is a 32-bit instruction word and `aarch64_feature_set` is the feature bitmask type.
- Feature macros include `AARCH64_FEATURE_V8`, `AARCH64_FEATURE_CRYPTO`, `AARCH64_FEATURE_FP`, `AARCH64_FEATURE_SIMD`, `AARCH64_FEATURE_CRC`, `AARCH64_ARCH_V8`, `AARCH64_ANY`, and feature set merge/clear/test helpers.
- Operand metadata is expressed by `enum aarch64_operand_class`, `enum aarch64_opnd`, `enum aarch64_opnd_qualifier`, and qualifier sequence arrays sized by `AARCH64_MAX_OPND_NUM` and `AARCH64_MAX_QLF_SEQ_NUM`.
- `struct aarch64_opcode` records mnemonic, opcode value, mask, instruction class, opcode enumerator, feature variant, operand list, qualifier alternatives, and flags.
- Opcode flags such as `F_ALIAS`, `F_HAS_ALIAS`, `F_P1` through `F_P3`, `F_COND`, `F_SF`, `F_SIZEQ`, `F_FPTYPE`, `F_PSEUDO`, `F_MISC`, `F_N`, and `F_OD` drive aliasing, disassembly priority, optional operands, and special encoding rules.
- `struct aarch64_opnd_info` captures parsed or decoded operand state, including registers, register lanes/lists, immediates, addresses, conditions, system registers, barriers, prefetch operations, and shifters.
- `struct aarch64_inst` carries the instruction word, selected opcode, conditional execution metadata, and operand array.
- Public functions include `aarch64_opcode_encode`, `aarch64_replace_opcode`, `aarch64_get_opcode`, `aarch64_print_operand`, `aarch64_operand_index`, `aarch64_get_expected_qualifier`, `aarch64_num_of_operands`, `aarch64_stack_pointer_p`, `aarch64_zero_register_p`, `aarch64_get_qualifier_esize`, and operand name/class/description helpers.

## Control Flow

Assembly parsing selects an `aarch64_opcode` entry, fills an `aarch64_inst`, and calls `aarch64_opcode_encode` to validate qualifiers, encode operands, and produce a 32-bit instruction. Alias entries can be converted to real opcodes through `aarch64_replace_opcode` when `F_CONV` and alias flags require canonical encoding.

Disassembly matches instruction words against opcode table masks, filters by feature variant, applies flags that describe special fields, fills `aarch64_opnd_info` entries, and uses `aarch64_print_operand` plus system/condition lookup tables to render textual operands. Diagnostics use `aarch64_operand_error` severity ordering so callers can keep the most useful error across multiple mnemonic templates.

## Dependencies

The header includes `bfd.h`, `bfd_stdint.h`, `<assert.h>`, and `<stdlib.h>`. It depends on BFD scalar types such as `bfd_boolean` and `bfd_vma`, generated or compiled opcode tables such as `aarch64_opcode_table`, and externally defined name/value tables for modifiers, system registers, barrier options, prefetch operations, and condition codes.

## Integration Points

The file is a contract between GAS, libopcodes, and disassembler code. GAS supplies parsed operands and fixup-aware `skip`/`present` state, while libopcodes owns instruction tables, qualifier matching, encoding/decoding logic, alias selection, operand printing, and AArch64-specific diagnostics.

## Risks

Enum order is explicitly part of the table contract for operands, qualifiers, modifiers, and opcode metadata; reordering breaks generated tables and parser/decoder assumptions. Flag bit packing overlaps optional operand indexes, defaults, priorities, and opcode-dependent values, so new flags must avoid existing ranges. Operand unions require using the correct member for the operand type. Feature checks are simple bit tests, so incorrectly merged feature sets can expose or hide instructions.

## Test and Build Signals

Build signals include successful compilation of assembler and disassembler users with BFD types visible. Functional signals include correct round-trips for aliases and canonical opcodes, proper feature gating for FP/SIMD/crypto/CRC instructions, accurate diagnostics for invalid variants or ranges, stable condition/system register lookup, and disassembly priority selecting preferred aliases only when intended.
