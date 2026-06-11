# Research: sources/llvm-project/llvm/utils/TableGen/DecoderTableEmitter.cpp

Source group: `group-007281-aceabbfa3d1b`
Grouped report: `Docs/researches/groups/group-007281-aceabbfa3d1b_research.md`

## `sources/llvm-project/llvm/utils/TableGen/DecoderTableEmitter.cpp`
- Purpose: serializes `DecoderTreeNode` trees into compact bytecode tables and annotates the output with readable comments and byte offsets.
- Important mechanics:
  - `computeNodeSize` and `computeTableSize` precompute exact serialized size, including ULEB128 lengths and optional leading bitwidth.
  - Node encoding is structural:
    - `CheckAny` becomes chained `OPC_Scope` blocks except for the last child.
    - `CheckAll` is pure concatenation.
    - `SwitchField` stores `(case value, child size)` pairs, with `0` sentinel size on the final case.
    - `CheckField`, `CheckPredicate`, `SoftFail`, and `Decode` emit compact operand payloads.
  - `emitComment` aligns human-readable trace text at a fixed comment column and labels each row with the starting byte index.
- Integration role: this is the serializer used by `DecoderEmitter` after logical tree construction; `TableInfo` side effects record whether predicate or soft-fail interpreter support is needed.
- Dependencies: `DecoderTree.h`, `FormattedStream`, `LEB128`, `StringExtras`, `format`.
- Risks:
  - Size computation and emission must stay perfectly in sync; the final assert on `CurrentIndex == TableSize` is the local safeguard.
  - Several optimizations are only “pretended” (`CheckAny`/`CheckAll` single-child flattening), so emitted structure is correct but not fully normalized.
- Study notes: the emitted table format is intentionally interpreter-oriented, not random-access.
