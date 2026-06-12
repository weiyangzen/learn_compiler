# Research: sources/yasm/libyasm/insn.h

## Purpose

`insn.h` defines the common base structures and helper API for YASM mnemonic instruction bytecodes, operands, and effective addresses.

## Important APIs/Data Structures

- `struct yasm_effaddr` is the base effective-address structure, starting with a displacement `yasm_value`, segment override, flags for displacement requirements, splitting, strength, PC-relative forcing, and pointed-data length.
- `yasm_insn_operand_type` distinguishes register, segment-register, memory, and immediate operands.
- `struct yasm_insn_operand` stores queue linkage, operand data union, optional segment expression, target modifier, size, dereference flag, strict flag, and operand type.
- `struct yasm_insn` stores the operand queue plus prefix and segment-prefix arrays with counts.
- Public helpers cover segment override, operand creation, queue iteration/appending, prefix addition, initialization, deletion, printing, and finalization.

## Control Flow

Architecture-specific instruction bytecode structs embed `yasm_insn` as their first member. Parser code creates operand nodes with the helper constructors and appends them. Architecture finalization/encoding can iterate operands using `yasm_insn_ops_first` and `yasm_insn_op_next`, which are macros over `STAILQ`.

The common finalize/delete functions are intended for architecture implementations to call from their bytecode callbacks.

## Dependencies

The header requires core types such as `yasm_value`, `yasm_expr`, `yasm_effaddr`, and `yasm_insn`. It also uses `uintptr_t`, `FILE`, queue macros, and export decoration.

## Integration Points

This is a contract between parsers and architecture back ends. Parser front ends set common operand flags (`deref`, `strict`, `size`, `seg`, `targetmod`), while encoders interpret them alongside architecture-specific effective-address and register data.

## Risks

- Base-structure layout requirements are strict: concrete architecture types must place `yasm_effaddr` or `yasm_insn` first.
- Bitfield widths cap operand size at 16 bits and operand type at 4 bits.
- Queue iteration macros expose representation, so callers can misuse links or mutate lists while iterating.
- `seg` expressions are stored separately from the memory effective address and require consistent ownership handling by users.

## Test/Build Signals

Build signals are architecture modules compiling against the base layout. Behavioral tests should cover operand creation, append order, prefix arrays, finalization simplification, and architecture-specific deletion callbacks.
