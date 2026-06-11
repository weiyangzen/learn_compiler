# Research: sources/llvm-project/llvm/utils/TableGen/Common/GlobalISel/GlobalISelMatchTableExecutorEmitter.h

Source group: `group-007279-446a7b2f6b65`
Grouped report: `Docs/researches/groups/group-007279-446a7b2f6b65_research.md`

## `sources/llvm-project/llvm/utils/TableGen/Common/GlobalISel/GlobalISelMatchTableExecutorEmitter.h`
- Purpose: abstract base for backends that emit target-specific `GIMatchTableExecutor` subclasses.
- Important symbols/configuration: the templated `emitCxxPredicateFns` helper generates enum IDs plus `switch`-based predicate functions; wrapper helpers specialize that pattern for MI, MO, and immediate predicates; public APIs emit executor impl fragments, predicate bitset declarations, temporary state fields, and feature initialization.
- Dependencies: `SubtargetFeatureInfo`, `ArrayRef`, `StringRef`, `Twine`, and backend-provided target info via pure virtuals like `getTarget()`, `getClassName()`, and predicate/custom-action emitters.
- Integration role: centralizes the common emission skeleton so target backends only provide target-specific predicate bodies, extra implementation, and custom action hooks.
- Risks: generated code assumes predicate bodies return explicitly; otherwise the helper inserts `llvm_unreachable`. The enum space is local to emitted functions, so ID consistency depends on callers using exactly the same predicate order as when encoding the match table.
- Study notes: read this before the `.cpp` file; it explains the contract target-specific selector/combiner emitters must implement.
