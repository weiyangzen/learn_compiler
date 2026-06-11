# Research: sources/llvm-project/llvm/utils/TableGen/MacroFusionPredicatorEmitter.cpp

Source group: `group-007283-8c4f98be7ae5`
Grouped report: `Docs/researches/groups/group-007283-8c4f98be7ae5_research.md`

## `sources/llvm-project/llvm/utils/TableGen/MacroFusionPredicatorEmitter.cpp`
- Purpose: `-gen-macro-fusion-pred` backend that turns `Fusion` records into predicate declarations/definitions for macro-op fusion checks.
- Important symbols/configuration: `MacroFusionPredicatorEmitter`, `emitMacroFusionDecl()`, `emitMacroFusionImpl()`, `emitPredicates()`, and the per-target handlers `emitFirstPredicate()`, `emitSecondPredicate()`, `emitBothPredicate()`. `IsCommutable` controls operand-commutation fallback logic.
- Dependencies: `CodeGenTarget`, `PredicateExpander`, TableGen `Record` APIs, `TargetInstrInfo` commutation helpers in emitted code.
- Integration role: emits `GET_<Target>_MACRO_FUSION_PRED_DECL` and `GET_<Target>_MACRO_FUSION_PRED_IMPL` sections for inclusion by target macro-fusion logic.
- Risks: unsupported `FusionTarget` or predicate subclasses are fatal; `FirstMI` may be null and only `WildcardPred` explicitly guards that case; raw code predicates bypass structural validation.
- Study notes: emitted predicates work on `MachineInstr` objects, not `MCInst`; `PredicateExpander` is configured with `setExpandForMC(false)` and `setByRef(false)`; `MRI` is always sourced from `SecondMI.getMF()`.
