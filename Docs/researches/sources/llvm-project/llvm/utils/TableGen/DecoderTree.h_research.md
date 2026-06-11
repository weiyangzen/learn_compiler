# Research: sources/llvm-project/llvm/utils/TableGen/DecoderTree.h

Source group: `group-007281-aceabbfa3d1b`
Grouped report: `Docs/researches/groups/group-007281-aceabbfa3d1b_research.md`

## `sources/llvm-project/llvm/utils/TableGen/DecoderTree.h`
- Purpose: defines the in-memory IR for decoder decision trees plus shared uniquing context for emitted predicate/decoder snippets.
- Shared context:
  - `DecoderContext` owns `PredicateSet` and `DecoderSet` (`SetVector<CachedHashString>`) and returns stable indices for reuse in tables.
- Node hierarchy:
  - `DecoderTreeNode` base with `KindTy`.
  - `CheckManyNode` shared container base for children.
  - `CheckAnyNode`: try children until one succeeds.
  - `CheckAllNode`: run children until one fails.
  - `CheckFieldNode`: compare a bit range to a value.
  - `SwitchFieldNode`: value-dispatch on a bit range with ordered cases in `std::map`.
  - `CheckPredicateNode`: feature/predicate gate.
  - `SoftFailNode`: records masks for soft-fail semantics but never hard-fails.
  - `DecodeNode`: terminal decode attempt carrying encoding name, target opcode, and decoder snippet index.
- Integration role: this IR is produced by `DecoderEmitter` and consumed by `DecoderTableEmitter`.
- Risks:
  - `DecodeNode::EncodingName` is a `StringRef`, so its lifetime depends on upstream storage remaining valid during emission.
  - `SwitchFieldNode` uses ordered cases; serialization/runtime assume deterministic ordering.
- Study notes: semantics are documented in comments and closely match the interpreter opcodes emitted later.
