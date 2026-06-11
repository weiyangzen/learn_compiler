# Research: sources/llvm-project/llvm/utils/TableGen/Common/VarLenCodeEmitterGen.h

Source group: `group-007280-141752f6c529`
Grouped report: `Docs/researches/groups/group-007280-141752f6c529_research.md`

## `sources/llvm-project/llvm/utils/TableGen/Common/VarLenCodeEmitterGen.h`
Purpose: declares the variable-length encoding model and the backend entry point.

Important symbols/configuration:
- `struct EncodingSegment`
  - `BitWidth`
  - `Value`
  - optional `CustomEncoder` / `CustomDecoder`
- `class VarLenInst`
  - owns parsed `Segments`
  - tracks `NumBits`
  - tracks whether any segment is dynamic via `HasDynamicSegment`
- `emitVarLenCodeEmitter(const RecordKeeper&, raw_ostream&)`

Dependencies:
- `llvm/TableGen/Record.h` for `Init`, `DagInit`, `RecordVal`, `StringRef`, `SmallVector`

Integration role:
- Shared state container between TableGen parsing and emitted encoder generation.

Risks:
- `VarLenInst` defaults to a null `TheDef`; most meaningful use requires construction from a real `DagInit`.
- `CustomDecoder` presence can mislead readers into expecting decoder generation here.

Study notes:
- `isFixedValueOnly()` is used to skip scratch-width growth when the encoding is entirely constant.
