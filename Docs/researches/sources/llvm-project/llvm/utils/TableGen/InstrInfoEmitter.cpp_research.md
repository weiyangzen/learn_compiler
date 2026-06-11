# Research: sources/llvm-project/llvm/utils/TableGen/InstrInfoEmitter.cpp

Source group: `group-007283-8c4f98be7ae5`
Grouped report: `Docs/researches/groups/group-007283-8c4f98be7ae5_research.md`

## `sources/llvm-project/llvm/utils/TableGen/InstrInfoEmitter.cpp`
- Purpose: `-gen-instr-info` backend that emits target instruction enums, `MCInstrDesc` tables, `TargetInstrInfo`/MC helper methods, operand metadata, predicate verifiers, and related lookup helpers.
- Important symbols/configuration: `InstrInfoEmitter`, `ExpandMIOperandInfo` CLI flag, `buildTargetSpecializedPseudoInstsMap()`, `GetOperandInfo()`, `emitOperandNameMappings()`, `emitOperandTypeMappings()`, `emitLogicalOperandSizeMappings()`, `emitTIIHelperMethods()`, `emitMCIIHelperMethods()`, `emitFeatureVerifier()`, `emitRecord()`.
- Dependencies: `CodeGenDAGPatterns`, `CodeGenInstruction`, `CodeGenSchedule`, `CodeGenTarget`, `PredicateExpander`, `SubtargetFeatureInfo`, `SequenceToOffsetTable`, TableGen helpers/emitters.
- Integration role: emits many guarded fragments such as `GET_INSTRINFO_ENUM`, `GET_INSTRINFO_MC_DESC`, `GET_INSTRINFO_HEADER`, `GET_INSTRINFO_CTOR_DTOR`, named-operand helpers, logical operand mappings, MC predicate helpers, verifier code, and the final map table.
- Risks: hard failures for unsupported `PointerLikeRegClass` usage, duplicate pseudo overrides, invalid `TSFlags`, and table-size overflows; feature verification only considers predicates imported into `SubtargetFeatureInfo`; X86-only operand-type emission is intentionally special-cased.
- Study notes: `MCInstrDesc` storage is tightly packed via `InstrTable` plus `OpInfoBase`; pseudo instructions can be replaced by target-specialized overrides before operand emission; named operand tables deduplicate identical mappings and skip fixed/predefined instructions through a dummy row.
