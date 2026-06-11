# Research: sources/llvm-project/llvm/unittests/Transforms/Utils/CodeMoverUtilsTest.cpp

Source group: `group-007269-148a05bbbe6b`
Grouped report: `Docs/researches/groups/group-007269-148a05bbbe6b_research.md`

## `sources/llvm-project/llvm/unittests/Transforms/Utils/CodeMoverUtilsTest.cpp`

- Purpose: validates `isSafeToMoveBefore` for instructions and whole basic blocks under dominance, post-dominance, operand-use ordering, control-flow equivalence, and memory dependence constraints.
- Important symbols:
  - local `run` helper materializes `DominatorTree`, `PostDominatorTree`, `AliasAnalysis`, `LoopInfo`, `ScalarEvolution`, and `DependenceInfo`.
  - under-test API: `isSafeToMoveBefore`.
- Dependencies/configuration: requires a rich analysis stack from `CodeMoverUtils`, `DependenceAnalysis`, `ScalarEvolutionExpander`, and IR with loops/branches/noalias pointers/calls.
- Integration role: acts as a semantic spec for motion legality:
  - disallows moving PHIs, terminators, operand producers after users, or effectful calls that may throw/sync;
  - checks flow/anti/output/input dependence handling for both straight-line and multi-block cases;
  - recognizes control-flow-equivalent regions where strict dominance is unnecessary.
- Risks:
  - these tests depend on current `DependenceInfo` answers and alias assumptions (`noalias`), so analysis precision changes can flip outcomes;
  - the fixture constructs `AliasAnalysis AA(TLI)` directly, which is intentionally minimal and may not match full optimization pipelines.
- Study notes: `IsSafeToMoveTest1` is the best overview of preconditions; `Test4` shows the control-flow-equivalence escape hatch; `Test5` and `Test6` mirror the same dependency taxonomy in straight-line and CFG-separated forms.
