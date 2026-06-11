# Research: sources/llvm-project/llvm/lib/Target/RISCV/RISCVInstrPredicates.td

Source group: `group-006572-56536dd05a32`
Grouped report: `Docs/researches/groups/group-006572-56536dd05a32_research.md`

## `sources/llvm-project/llvm/lib/Target/RISCV/RISCVInstrPredicates.td`
- Purpose: central catalog of target instruction predicates and scheduling predicates used across codegen, sched models, and MIR/MC matching.
- Important symbols: sched predicates like `VLDSX0Pred`, `SingleElementVecFP64SchedPred`, `RV32SchedPred`; TIIPredicates such as `isSEXT_W`, `isZEXT_W`, `isSelectPseudo`, `isVectorConfigInstr`, `isScalarExtractInstr`, `isFaultOnlyFirstLoad`, `ignoresVXRM`.
- Dependencies/config: built from generic predicate combinators (`CheckOpcode`, `CheckRegOperand`, `CheckImmOperand`, `!instances<Pseudo>(regex)`); several predicates depend on regex expansion of pseudo opcode sets.
- Integration role: these predicates let later passes and machine models recognize semantic instruction classes without hardcoding full opcode lists repeatedly.
- Risks/study notes: some predicates operate on MCInst operand numbering rather than MachineInstr numbering, noted explicitly for `VLDSX0Pred`; regex-based pseudo collection is powerful but can silently change behavior when new pseudo names match the pattern.
