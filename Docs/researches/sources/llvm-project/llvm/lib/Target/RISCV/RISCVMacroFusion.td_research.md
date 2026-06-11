# Research: sources/llvm-project/llvm/lib/Target/RISCV/RISCVMacroFusion.td

Source group: `group-006572-56536dd05a32`
Grouped report: `Docs/researches/groups/group-006572-56536dd05a32_research.md`

## `sources/llvm-project/llvm/lib/Target/RISCV/RISCVMacroFusion.td`
- Purpose: TableGen definitions for macro-fusion predicates/tuning knobs covering arithmetic, loads, logic, shifts, and bit-extract patterns.
- Important symbols: fusion defs such as `TuneLUIADDIFusion`, `TuneAUIPCADDIFusion`, `TuneLDADDFusion`, `TuneFusionMulAdd`, `TuneFusionAddMem`, `TuneFusionShiftBitExtract`; shared opcode lists `Load`, `LoadStore`, `LogicOp`, `LogicImmOp`, `ShiftLeft`, `ShiftRight`.
- Dependencies/config: uses `SimpleFusion`/`Fusion` templates plus MC predicate combinators (`CheckOpcode`, `CheckSameRegOperand`, `CheckImmOperandRange`); some fusions set `IsCommutable = 1` or add `epilog` code predicates for width matching and immediate comparisons.
- Integration role: declarative tuning surface for subtarget scheduling/microarchitecture models to enable specific fusion opportunities.
- Risks/study notes: several patterns rely on subtle operand constraints not obvious from the name, especially `mul-add`, `add-mem`, and shifted extract fusion; because these are tune predicates, support is opt-in via subtarget hooks rather than unconditional legality.
