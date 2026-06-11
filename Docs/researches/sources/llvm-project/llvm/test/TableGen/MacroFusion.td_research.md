# Research: sources/llvm-project/llvm/test/TableGen/MacroFusion.td

Source group: `group-006991-68423cbea2bd`
Grouped report: `Docs/researches/groups/group-006991-68423cbea2bd_research.md`

## `sources/llvm-project/llvm/test/TableGen/MacroFusion.td`
Purpose: tests macro-fusion predicate generation and subtarget feature plumbing. Important symbols are `Fusion`, `SimpleFusion`, `SingleFusion`, `BothFusionPredicateWithMCInstPredicate`, `CheckOpcode`, `CheckRegOperand`, `FirstInstHasSameReg`, plus `Inst0/1/2`; dependency is `Target.td`, asm writer setup, subtarget generation, and fusion predicate emitter. Integration role: checks emitted declarations/implementations for fusion predicates, including commutable operand logic and single-use checks, then verifies subtarget feature entries and `getMacroFusions()` assembly. Risk/study note: dense reference for generated fusion matcher structure.
