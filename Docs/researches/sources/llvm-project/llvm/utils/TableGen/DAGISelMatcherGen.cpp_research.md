# Research: sources/llvm-project/llvm/utils/TableGen/DAGISelMatcherGen.cpp

Source group: `group-007280-141752f6c529`
Grouped report: `Docs/researches/groups/group-007280-141752f6c529_research.md`

## `sources/llvm-project/llvm/utils/TableGen/DAGISelMatcherGen.cpp`
Purpose: converts one `PatternToMatch` variant into matcher IR plus result-emission steps.

Important symbols/configuration:
- `MatcherGen`
- Source-side matching state:
  - `PatWithNoTypes`
  - `VariableMap`
  - `NamedComplexPatternOperands`
  - `MatchedChainNodes`
  - `MatchedComplexPatterns`
  - `PhysRegInputs`
- Major phases:
  - `InferPossibleTypes`
  - `EmitMatchCode`
  - `EmitLeafMatchCode`
  - `EmitOperatorMatchCode`
  - `EmitResultCode`
- Public backend entry:
  - `ConvertPatternToMatcherList`

Dependencies:
- `CodeGenDAGPatterns`, `CodeGenInstruction`, `CodeGenRegisters`, `CodeGenTarget`
- matcher IR definitions
- TableGen error reporting

Integration role:
- Bridges declarative DAG patterns to the matcher IR later optimized and serialized by other files.

Risks:
- Some capabilities are explicitly unsupported, such as `RegisterByHwMode` in SelectionDAG result patterns.
- ComplexPattern handling relies on naming discipline; unnamed complex-pattern uses are fatal.
- Type-check emission is iterative and subtle: explicit checks are inserted only where inference cannot fully resolve types.

Study notes:
- Matching and result emission are deliberately separate.
- The generator tracks chains, glue, memrefs, variadic roots, implicit defs, and target immediates, so this file contains much of the real semantic lowering logic of TableGen DAG patterns.
