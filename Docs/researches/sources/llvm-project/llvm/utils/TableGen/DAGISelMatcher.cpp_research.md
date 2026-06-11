# Research: sources/llvm-project/llvm/utils/TableGen/DAGISelMatcher.cpp

Source group: `group-007280-141752f6c529`
Grouped report: `Docs/researches/groups/group-007280-141752f6c529_research.md`

## `sources/llvm-project/llvm/utils/TableGen/DAGISelMatcher.cpp`
Purpose: implements matcher-node printing, equality nuances, and contradiction checks for the DAG isel matcher IR.

Important symbols/configuration:
- `Matcher::canMoveBeforeNode` encodes safe local reordering rules for optimizer passes.
- `CheckPredicateMatcher` constructor stores originating predicate fragment and operand bindings.
- `printImpl` methods provide textual dumps for all matcher node kinds.
- `isEqualImpl` overrides handle semantic equality, notably `CheckOpcodeMatcher` comparing opcode enum names rather than pointer identity.
- `TypesAreContradictory` handles `MVT`, `ValueTypeByHwMode`, and special pointer-like cases (`pAny`, `iPTR`, `cPTR`).

Dependencies:
- Matcher class hierarchy from `DAGISelMatcher.h`
- `CodeGenDAGPatterns`, `CodeGenInstruction`, `CodeGenRegisters`, `CodeGenTarget`
- `dbgs()` / `raw_ostream`

Integration role:
- Supplies the semantics used by optimization/factoring passes and debug dumps during matcher construction.

Risks:
- Contradiction logic is intentionally conservative for hw-mode types; missing defaults prevent proving contradiction.
- Many printouts still contain `todo` markers for richer diagnostics.

Study notes:
- This file is worth reading together with `DAGISelMatcherOpt.cpp`: optimizer transformations depend directly on `isEqual`, `isContradictory`, and move-safety rules defined here.
