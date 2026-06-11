# Research: sources/llvm-project/llvm/utils/TableGen/DAGISelEmitter.cpp

Source group: `group-007280-141752f6c529`
Grouped report: `Docs/researches/groups/group-007280-141752f6c529_research.md`

## `sources/llvm-project/llvm/utils/TableGen/DAGISelEmitter.cpp`
Purpose: top-level backend driver for generating SelectionDAG instruction selectors.

Important symbols/configuration:
- `DAGISelEmitter`
- Cost helpers:
  - `getResultPatternCost`
  - `getResultPatternSize`
- `PatternSortingPredicate` orders patterns by:
  - vector preference
  - FP preference
  - source-pattern complexity
  - destination instruction cost
  - destination code size
  - stable source ID

Dependencies:
- `CodeGenDAGPatterns`, `CodeGenInstruction`, `CodeGenTarget`
- matcher pipeline APIs: `ConvertPatternToMatcherList`, `OptimizeMatcher`, `EmitMatcherTable`
- `TGTimer` for phase timing

Integration role:
- Orchestrates the full DAG-isel flow: parse patterns, sort, expand variants, optimize matcher trees, emit matcher tables.

Risks:
- Matching priority is heuristic, not true machine-cost modeling; comments call out the temporary nature of instruction-cost calculation.
- Stable sorting is required for deterministic output when one source pattern expands into multiple variants.

Study notes:
- This file is the control plane; almost all detailed matcher semantics live in the matcher/gen/opt/emitter files.
