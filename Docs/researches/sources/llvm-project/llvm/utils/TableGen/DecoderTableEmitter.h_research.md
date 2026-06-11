# Research: sources/llvm-project/llvm/utils/TableGen/DecoderTableEmitter.h

Source group: `group-007281-aceabbfa3d1b`
Grouped report: `Docs/researches/groups/group-007281-aceabbfa3d1b_research.md`

## `sources/llvm-project/llvm/utils/TableGen/DecoderTableEmitter.h`
- Purpose: declares the serializer for `DecoderTreeNode` graphs into decoder bytecode tables.
- Key interfaces:
  - `DecoderTableInfo` flags whether generated tables require predicate checks or soft-fail handling.
  - `DecoderTableEmitter::emitTable` is the single public entry point.
- Internal state:
  - Stores `formatted_raw_ostream OS` by value, plus `IndexWidth`, `CurrentIndex`, and `LineStartIndex` for formatted annotated output.
- Private responsibilities are split cleanly into:
  - sizing (`computeNodeSize`, `computeTableSize`)
  - low-level byte emission (`emitOpcode`, `emitByte`, `emitUInt8`, `emitULEB128`)
  - comment formatting
  - one emitter per node kind
- Integration role: header boundary between logical decoder-tree construction and physical bytecode emission.
- Risks/study notes:
  - `formatted_raw_ostream` ownership by value means the emitter wraps the passed stream rather than borrowing a reference type directly.
  - The node-specific emission methods mirror `DecoderTreeNode::KindTy`; additions there must be kept synchronized here.
