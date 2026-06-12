# Research: sources/yasm/libyasm/insn.c

## Purpose

`insn.c` implements common mnemonic-instruction support shared by architecture back ends: effective-address segment overrides, operand constructors, operand list management, prefix storage, initialization/deletion, debug printing, and final expression simplification.

## Important APIs/Data Structures

- `yasm_ea_set_segreg()` sets an effective address segment override and warns on multiple nonzero overrides.
- Operand constructors create register, segment-register, memory, and immediate operands with common fields initialized.
- `yasm_operand_create_imm()` special-cases identity register expressions and returns a register operand instead of an immediate.
- Instruction list APIs append operands and add prefix/segment-prefix arrays through `yasm_xrealloc()`.
- `yasm_insn_initialize()` sets up empty queues and counters.
- `yasm_insn_delete()` frees operands, immediate expressions, memory effective addresses through an architecture callback, and prefix arrays.
- `yasm_insn_finalize()` simplifies operand expressions and rewrites expression errors with operand context.

## Control Flow

Architecture code initializes the base `yasm_insn`, appends operands, adds prefixes as parsed, then finalizes. Finalization iterates operands in list order. Memory displacements are leveled with constant folding and identity simplification, but register-multiply identities are preserved because architecture-specific memory parsers may depend on forms such as `reg*1`. Immediate expressions are simplified more aggressively. If simplification sets an error, finalization fetches it, preserves existing xref data, re-emits it with context text such as "in memory expression" or "in immediate expression", and returns.

Deletion later walks the operand queue, dispatches memory effective-address destruction to the caller, destroys immediate expressions directly, frees operand nodes, and frees prefix arrays when present.

## Dependencies

- `expr.h` supplies expression inspection, simplification, destruction, and printing.
- `value.h` contributes the displacement value type embedded in effective addresses.
- `errwarn.h` supplies warnings and contextual error rewriting.
- `bytecode.h`, `arch.h`, and core headers provide base architecture/instruction integration types.

## Integration Points

This file provides the base behavior for architecture-specific instruction bytecodes whose first field is `yasm_insn`. Parsers create operands with these helpers; architecture encoders inspect finalized operands, prefixes, segment overrides, sizes, dereference flags, strict flags, and target modifiers.

## Risks

- `yasm_operand_create_mem()` assumes `ea` is non-null and reads `ea->data_len`.
- Segment override warnings keep the leftmost override by overwriting `ea->segreg` with the passed value after warning text says "using leftmost"; this wording/behavior should be checked before changing parser order.
- Finalization mutates expression pointers; callers must not keep stale subexpression pointers.
- Debug printing leaves architecture-specific register/effective-address printers commented out, so output is partial.
- Delete correctness depends on the architecture-provided `ea_destroy` matching the concrete effective-address type.

## Test/Build Signals

Signals include instruction parser/encoder tests involving immediate simplification, memory expressions preserving `reg*1`, duplicate segment overrides, strict size operands, and cleanup under architecture-specific effective-address destructors. Build coverage should include all architecture modules embedding `yasm_insn`.
