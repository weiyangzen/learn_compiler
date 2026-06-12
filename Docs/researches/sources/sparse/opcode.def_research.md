# Research: sources/sparse/opcode.def

## Purpose
`opcode.def` is the central X-macro definition file for Sparse IR opcodes. It enumerates every opcode, opcode range alias, arity, operation flags, and metadata links used to negate, swap, convert signed/unsigned variants, and map integer operations to floating-point equivalents.

## Important APIs/Data Structures
- `OPCODE(name, negated, swapped, sign, float, arity, flags)` rows define individual `OP_*` enum values and opcode-table metadata.
- `OPCODE_RANGE(name, start, end)` rows define inclusive enum aliases such as `OP_TERMINATOR`, `OP_BINARY`, `OP_FPCMP`, `OP_BINCMP`, and `OP_UNOP`.
- Flags referenced here are declared by `opcode.h`: `OPF_TARGET`, `OPF_COMMU`, `OPF_ASSOC`, `OPF_BINOP`, `OPF_COMPARE`, `OPF_SIGNED`, and `OPF_UNSIGNED`.
- Metadata columns encode semantic transforms: comparison negation, operand swapping, signed/unsigned alternate opcode, floating-point alternate opcode, and operand arity.

## Control Flow
This file has no runtime control flow. It is consumed by macro definitions in other files, especially `opcode.h`, to generate enums and table entries. The order of rows matters because range aliases are based on contiguous opcode spans.

## Dependencies
`opcode.def` depends on the includer defining `OPCODE` and `OPCODE_RANGE`. Its flag names depend on `opcode.h` or another includer defining the same `OPF_*` constants before expansion.

## Integration Points
- `opcode.h` includes this file to build `enum opcode`.
- IR consumers can use the generated ranges for compact switch cases, for example `OP_BINARY ... OP_BINARY_END`.
- Optimizers and checkers rely on the metadata being consistent with actual instruction semantics.

## Risks
- Inserting a new opcode inside a range changes range membership and switch behavior.
- Incorrect negated/swapped/sign/float metadata can silently break compare simplification, type conversion, or floating-point lowering.
- The `arity` field is only 2 bits wide in `opcode.h`, so arities above 3 would not fit without changing the table layout.

## Test/Build Signals
- Build failures would occur if an opcode references an undefined flag or transform target.
- Runtime validation should exercise optimizer/checker switch ranges and generated opcode-table lookups after opcode additions.
