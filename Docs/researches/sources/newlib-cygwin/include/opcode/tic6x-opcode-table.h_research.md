# Research: sources/newlib-cygwin/include/opcode/tic6x-opcode-table.h

## Purpose

`tic6x-opcode-table.h` is the declarative opcode inventory for the TI C6x target. It is not a normal standalone header: users define `INSN`, `INSNE`, `INSNU`, and related expansion macros, then include this file to generate enum values, opcode-table initializers, or other derived data from the same instruction list. The file maps each mnemonic variant to a functional unit, instruction format, pipeline type, ISA availability mask, opcode flags, fixed field constraints, source operand descriptors, and variable field encodings.

## Important APIs and Data Structures

- `INSN(...)`, `INSNE(...)`, `INSNU(...)`, and `INSNUE(...)` entries are the effective API. Their arguments match the `tic6x_opcode` layout declared in `tic6x.h`.
- Helper macros such as `FIX*`, `OP*`, and `ENC*` build fixed-field arrays, operand arrays, and variable-field encoding arrays.
- Operand helper macros such as `ORREG1`, `OWREG1`, `OACST`, `OLCST`, `ORMEMSW`, and `OWMEMLW` instantiate `tic6x_operand_info` values with operand form, size, read/write role, and pipeline timing.
- Fixed-field helpers `RAN(id, min, max)` and `FIX(id, val)` bind table entries to `tic6x_insn_field_id` values.
- Encoding helpers `ENC(id, meth, op)` bind instruction fields to `tic6x_coding_method` values and source operand indices.

## Control Flow

The control flow is preprocessor-driven. A consumer defines the `INSN`-family macros, includes this table, and receives one expansion per opcode variant. Individual entries then combine fixed fields, operands, and encodings. Ambiguous mnemonic variants use `INSNE` or `INSNUE` to provide a distinct enum suffix; ordinary variants use the mnemonic, functional unit, and format to form generated names.

## Dependencies

This file depends on declarations and enum names from `tic6x.h`, including field IDs, operand forms, read/write modes, functional units, format IDs, pipeline IDs, ISA masks, and flags. It also assumes `CONCAT2`-style token concatenation is available through the including context. It is tightly coupled to the instruction formats in `tic6x-insn-formats.h` because every fixed or variable field name must exist in the selected format.

## Integration Points

The table is included by `tic6x.h` to construct `tic6x_opcode_id` and is expected to be included by opcode implementation code to construct `tic6x_opcode_table`. Assemblers use the operand and encoding metadata to match source operands and emit fields. Disassemblers use the same entries plus fixed fields and masks to recognize instruction words and reconstruct operands. Scheduler or packet validation code can use the pipeline type and flags to enforce execute-packet constraints.

## Risks

- The file is large and macro-heavy, so a small macro argument mismatch can silently corrupt generated enum names or table initializers.
- Operand timing and read/write descriptors are part of semantic correctness; inaccurate descriptors can affect hazard checking even if encoding still works.
- 16-bit compact instruction support adds pseudo opcode bits and special flags that must stay aligned with `tic6x.h`.
- Entries with preference flags, cross-path restrictions, or ISA masks can create subtle assembler ambiguity if variants overlap.
- Because this is not guarded as a conventional include, including it with incomplete or stale macro definitions can produce confusing compiler errors.

## Test and Build Signals

Useful build signals include successful compilation of the C6x opcode table, absence of duplicate enum names from `tic6x_opcode_id`, and no initializer-size warnings for fixed fields, operands, or variable fields. Behavioral signals should include assembler/disassembler round trips for representative arithmetic, load/store, branch, compact 16-bit, macro, and ISA-specific instructions, especially ambiguous mnemonics using `INSNE` and entries with `TIC6X_FLAG_PREFER`.
