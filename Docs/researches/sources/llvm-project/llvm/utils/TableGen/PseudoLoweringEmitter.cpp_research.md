# Research: sources/llvm-project/llvm/utils/TableGen/PseudoLoweringEmitter.cpp

Source group: `group-007283-8c4f98be7ae5`
Grouped report: `Docs/researches/groups/group-007283-8c4f98be7ae5_research.md`

## `sources/llvm-project/llvm/utils/TableGen/PseudoLoweringEmitter.cpp`
- Purpose: `-gen-pseudo-lowering` backend that generates `AsmPrinter::lowerPseudoInstExpansion` for lowering pseudo `MachineInstr`s to concrete `MCInst`s.
- Important symbols/configuration: `OpData` union with `MapKind { Operand, Imm, Reg }`, `PseudoExpansion`, `addOperandMapping()`, `evaluateExpansion()`, `emitLoweringEmitter()`.
- Dependencies: `CodeGenInstruction`, `CodeGenTarget`, `IndexedMap`, `StringMap`, TGTimer, TableGen error/reporting utilities.
- Integration role: scans `PseudoInstExpansion`/`Instruction` records, validates `ResultInst` DAGs, and emits one opcode-switch lowering fragment for the target `AsmPrinter`.
- Risks: only single-instruction expansions are supported; destination instructions cannot be pseudo or codegen-only; operand name/type/suboperand mismatches are fatal; unsupported DAG arg kinds hit `llvm_unreachable`.
- Study notes: `zero_reg` is treated specially and emitted as register `0`; `RegisterByHwMode` lowers via a runtime hw-mode resolver; variadic destination instructions append remaining source operands after the mapped fixed operands.
