# Research: sources/llvm-project/llvm/utils/TableGen/DAGISelMatcherEmitter.cpp

Source group: `group-007280-141752f6c529`
Grouped report: `Docs/researches/groups/group-007280-141752f6c529_research.md`

## `sources/llvm-project/llvm/utils/TableGen/DAGISelMatcherEmitter.cpp`
Purpose: lowers matcher IR into a compact bytecode-style matcher table plus helper functions that the generated selector interprets.

Important symbols/configuration:
- CLI flags:
  - `-omit-comments`
  - `-instrument-coverage`
- Main class `MatcherTableEmitter`
- Key responsibilities:
  - count opcode usage for histograms
  - deduplicate predicates and complex patterns
  - compress operand lists with `SequenceToOffsetTable`
  - remap `ValueTypeByHwMode` IDs by usage frequency
  - emit `MatcherTable[]`, `OperandLists[]`, predicate helpers, xform helpers, and optional coverage tables
- Encoding helpers:
  - `EmitVBRValue`
  - `EmitSignedVBRValue`
  - `emitMVT`
  - `emitValueTypeByHwMode`

Dependencies:
- `SequenceToOffsetTable`, `LEB128`, `CommandLine`, `SourceMgr`
- `CodeGenDAGPatterns`, `CodeGenInstruction`, `CodeGenRegisters`, `CodeGenTarget`
- matcher IR from `DAGISelMatcher.h`

Integration role:
- This is the serialization layer from high-level matcher nodes to the final generated `SelectCode` implementation and supporting dispatch helpers.

Risks:
- Output format is size-sensitive and tightly packed; adding matcher kinds or changing encoding widths requires synchronized consumer changes.
- Coverage mode embeds pattern/include strings and affects emitted table shape.
- `getIncludePath` depends on source locations being valid in `SrcMgr`.

Study notes:
- There are two passes over matchers: first size computation with comments suppressed, then actual emission using the precomputed child sizes.
- The file handles many micro-optimizations, such as specialized opcodes for common child numbers, small predicates, and common integer/value-type cases.
