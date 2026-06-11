# Research: sources/llvm-project/llvm/utils/TableGen/Common/CodeGenInstAlias.h

Source group: `group-007276-af21de270678`
Grouped report: `Docs/researches/groups/group-007276-af21de270678_research.md`

## `sources/llvm-project/llvm/utils/TableGen/Common/CodeGenInstAlias.h`
Purpose: declares the analyzed representation of an `InstAlias` definition.

Important symbols/configuration:
- `CodeGenInstAlias` stores `TheDef`, assembly string, raw `Result` DAG, decoded `ResultInst`, flattened `ResultOperands`, and `ResultInstOperandIndex`.
- Nested `ResultOperand` models one alias result operand as one of:
  - `K_Record`: named operand/class reference
  - `K_Imm`: immediate
  - `K_Reg`: concrete register or null `zero_reg`
- Factory constructors (`createRecord`, `createImmediate`, `createRegister`) and typed accessors encode this tagged-union design.

Dependencies/integration role:
- Serves as the stable intermediate form between TableGen record parsing and downstream instruction-alias emission/consumption.
- Depends only on forward declarations plus STL/`StringRef`, keeping the interface lightweight.

Risks:
- `ResultOperand` is manual tagged storage rather than `std::variant`; correctness depends on callers respecting `Kind`.
- `ResultInstOperandIndex` uses `-1` sentinel for “whole operand/no suboperand split”, so consumers must preserve that convention exactly.

Study notes:
- This header is compact; most semantics live in the `.cpp`.
- Understanding the distinction between flattened `ResultOperands` and instruction operand/suboperand coordinates is key.
