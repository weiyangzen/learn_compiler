# Research: sources/llvm-project/llvm/utils/TableGen/Common/CodeGenSchedule.cpp

Source group: `group-007278-38b98c6bc392`
Grouped report: `Docs/researches/groups/group-007278-38b98c6bc392_research.md`

## `sources/llvm-project/llvm/utils/TableGen/Common/CodeGenSchedule.cpp`
Purpose: builds LLVM TableGen’s in-memory scheduling model from target records, including processor models, `SchedRead`/`SchedWrite` graphs, inferred scheduling classes, processor resources, and STI/TII predicate metadata.

Important symbols/configuration:
- `InstrsOp` and `InstRegexOp` extend `SetTheory` so `InstRW` dags can name instructions explicitly or via regex. `InstRegexOp` optimizes prefix matches by binary-searching sorted pseudo/non-pseudo instruction ranges.
- `CodeGenSchedModels::CodeGenSchedModels(...)` is the orchestration pipeline. Order matters: processors, RW collection, classes, itineraries, variants, resources, optional processor info, predicates, then completeness checks.
- `processSTIPredicate`, `constructOperandMask`, `collectSTIPredicates`, and `OpcodeInfo::addPredicateForProcModel` compress `InstructionEquivalenceClass` data into per-opcode predicate groups keyed by processor masks and operand masks.
- `collectSchedRW`, `expandRWSequence`, `expandRWSeqForProc`, `findOrInsertRW` normalize explicit and inferred RW sequences, including aliases and `WriteSequence`.
- `collectSchedClasses`, `createInstRWClass`, `inferSchedClasses`, `inferFromRW`, and the `PredTransitions` machinery expand `SchedVariant` and `InstRW` data into runtime scheduling transitions.
- `collectProcResources`, `addWriteRes`, `addReadAdvance`, `addProcResource`, `verifyProcResourceGroups` attach per-processor resource units/groups and validate overlapping resource groups.

Dependencies:
- Heavily coupled to `Record`, `RecordKeeper`, `CodeGenTarget`, `CodeGenInstruction`, `SetTheory`, `Regex`, `APInt`, and LLVM error/reporting APIs.
- Assumes instruction ordering/splitting from `CodeGenTarget` (`generic`, `pseudo`, `non-pseudo`) and record schema names like `Processor`, `InstRW`, `ItinRW`, `SchedAlias`, `SchedVariant`, `ProcResGroup`.

Integration role:
- This is the core source behind emitted machine scheduling models for backends and tools like subtarget emitters and `llvm-mca`-relevant processor metadata.
- It also bridges instruction predicates (`STIPredicate`, `TIIPredicate`) into structured forms consumable by downstream emitters.

Risks:
- Variant expansion is combinatorial in shape; the code tries to control growth with mutual-exclusion reasoning, but the algorithm is still sensitive to complex `SchedVariant` graphs.
- Many invariants are enforced with fatal errors or assertions, so malformed target descriptions fail hard rather than degrade gracefully.
- `getSchedRWIdx` is linear over vectors; correctness is prioritized over lookup efficiency here.
- Alias/variant overlap rules are subtle; duplicate processor-specific aliases or overlapping `InstRW` definitions are common authoring hazards.

Study notes:
- Read constructor call order first; most later helpers assume prior phases populated maps/vectors.
- The most nontrivial logic is in `PredTransitions`: it breadth-first expands variant operands into predicate-guarded scheduling transitions.
- `checkCompleteness()` explains the model author’s contract for a “complete” processor model.
