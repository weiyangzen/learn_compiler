# Research: sources/llvm-project/llvm/utils/TableGen/DAGISelMatcher.h

Source group: `group-007280-141752f6c529`
Grouped report: `Docs/researches/groups/group-007280-141752f6c529_research.md`

## `sources/llvm-project/llvm/utils/TableGen/DAGISelMatcher.h`
Purpose: defines the in-memory matcher IR used between DAG pattern parsing and emitted selector-table generation.

Important symbols/configuration:
- Core APIs:
  - `ConvertPatternToMatcherList`
  - `OptimizeMatcher`
  - `EmitMatcherTable`
- Base classes:
  - `MatcherBase`
  - `Matcher`
  - `MatcherList`
- Matcher node kinds cover:
  - navigation/recording (`MoveChild`, `RecordNode`, `Scope`, ...)
  - predicates (`CheckOpcode`, `CheckType`, `CheckComplexPat`, ...)
  - emission (`EmitNode`, `EmitRegister`, `CompleteMatch`, `MorphNodeTo`, ...)
- `MatcherList` is a custom singly linked list with splicing/erasure operations used heavily by optimizer passes.

Dependencies:
- `InfoByHwMode.h`, `MachineValueType.h`, LLVM ADTs, casts, and forward declarations for the TableGen model.

Integration role:
- This is the central IR contract shared by matcher generation, optimization, debugging, and table emission.

Risks:
- `MatcherList` becomes logically immutable once `Size` is set; many mutators assert `Size == 0`.
- The large `KindTy` enum is tightly coupled to emitter/opcode logic elsewhere; additions must be propagated carefully.

Study notes:
- `Matcher` separates structural equality from contradiction, enabling optimizer passes to factor or reorder checks safely.
- `EmitNodeMatcherCommon` carries most codegen payload state, while `EmitNodeMatcher` vs `MorphNodeToMatcher` differ mainly in how results are finalized.
