# Research: sources/llvm-project/llvm/utils/TableGen/Common/CodeGenSchedule.h

Source group: `group-007278-38b98c6bc392`
Grouped report: `Docs/researches/groups/group-007278-38b98c6bc392_research.md`

## `sources/llvm-project/llvm/utils/TableGen/Common/CodeGenSchedule.h`
Purpose: declares the data model used by TableGen scheduling analysis: per-RW descriptors, scheduling classes, processor models, register files, predicate grouping, and the `CodeGenSchedModels` façade.

Important symbols/configuration:
- `CodeGenSchedRW` represents explicit or inferred read/write types; flags distinguish reads vs writes, aliases, variants, variadic behavior, and sequences.
- `CodeGenSchedTransition` models runtime transitions from one scheduling class to another, induced by `SchedVariant` predicates.
- `CodeGenSchedClass` is the main instruction scheduling bucket. It can represent itinerary-only, global RW-based, `InstRW`-refined, or inferred variant classes.
- `CodeGenRegisterCost` and `CodeGenRegisterFile` expose register-pressure metadata for external consumers.
- `CodeGenProcModel` aggregates per-processor itineraries, resource defs, `WriteRes`/`ReadAdvance` maps, unsupported features, register files, retire/load/store queue info.
- `PredicateInfo`, `OpcodeInfo`, `OpcodeGroup`, and `STIPredicateFunction` capture processor-sensitive instruction predicate groupings.
- `CodeGenSchedModels` owns all collected scheduling state and exposes lookup/build helpers such as `findRWs`, `expandRWSequence`, `addSchedClass`, `findProcResUnits`, and `getSTIPredicates`.

Dependencies:
- Pulls in `Record.h`, `SetTheory.h`, `APInt`, dense containers, and `CodeGenInstruction`/`CodeGenTarget` forward declarations.
- Public API assumes callers understand LLVM TableGen record classes like `SchedWrite`, `SchedReadAdvance`, `ProcResourceUnits`, `Processor`, `Instruction`.

Integration role:
- Header-level contract for scheduling-aware TableGen backends and support code.
- Encodes the ownership layout that `CodeGenSchedule.cpp` fills and that emitters read.

Risks:
- Many fields are cross-phase mutable vectors/maps with ordering invariants; misuse outside the intended build sequence would be fragile.
- Several semantics are encoded by sentinel values, especially processor index `0` meaning “generic/all processors”.

Study notes:
- The comments on `CodeGenSchedClass` and `CodeGenProcModel` are especially useful; they explain the four scheduling-class categories and inferred-model behavior.
- `STIPredicateFunction::addOpcode` groups adjacent opcodes only when `OpcodeInfo` predicate lists are identical; ordering from the `.cpp` side is therefore significant.
