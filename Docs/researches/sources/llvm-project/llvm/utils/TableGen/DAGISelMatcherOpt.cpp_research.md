# Research: sources/llvm-project/llvm/utils/TableGen/DAGISelMatcherOpt.cpp

Source group: `group-007280-141752f6c529`
Grouped report: `Docs/researches/groups/group-007280-141752f6c529_research.md`

## `sources/llvm-project/llvm/utils/TableGen/DAGISelMatcherOpt.cpp`
Purpose: performs local peephole optimization and factoring on matcher IR before bytecode emission.

Important symbols/configuration:
- `ContractNodes`:
  - folds sequences like `MoveChild + Record` into `RecordChild`
  - converts `MoveParent + MoveChild` into `MoveSibling`
  - turns `EmitNode + CompleteMatch` into `MorphNodeTo` when safe
- `FactorNodes`:
  - factors common leading checks under `Scope`
  - builds `SwitchOpcodeMatcher` or `SwitchTypeMatcher` when all branches qualify
- `OptimizeMatcher` runs `ContractNodes` then `FactorNodes`

Dependencies:
- `CodeGenDAGPatterns`
- matcher IR plus its equality/contradiction/reordering APIs
- debug logging

Integration role:
- Reduces matcher size and improves runtime dispatch structure before final table serialization.

Risks:
- Transformations depend on exact matcher semantics and result ordering; the `MorphNodeTo` conversion is guarded by chain/glue/result checks for that reason.
- Factoring logic is heuristic and local; unexpected matcher ordering can block optimization.

Study notes:
- This file is easiest to understand by reading alongside `DAGISelMatcher.cpp`, since it leans on `isEqual`, `isContradictory`, and `canMoveBeforeNode`.
- `Scope` is the main factoring unit; once all children start with opcode or type checks, it can collapse into faster switch-based dispatch.
